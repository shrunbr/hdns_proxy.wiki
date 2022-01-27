For this guide, I will be assuming that you are using Ubuntu 20.04 to run hdns_proxy. If you are not running Ubuntu 20.04 or the Debian equivalent, then replace any Ubuntu/Debian-specific syntax with whatever is appropriate for your distro.

## Docker Installation

To install Docker, please follow the steps outlined in the [official Docker documentation for Ubuntu](https://docs.docker.com/engine/install/ubuntu/).

You may also want Docker Compose, those steps are outlined in the [official Docker Compose documentation](https://docs.docker.com/compose/install/). Ensure you click on the appropriate OS tab when getting down to the install section.

## Running hdns_proxy the quick way

The absolute quickest way to run hdns_proxy is to take the [docker-compose.yml](https://github.com/shrunbr/hdns_proxy/blob/master/docker-compose.yml) and the Caddyfile example provided in the README and run it.

1. Create /opt/caddy/Caddyfile
2. Within /opt/caddy/Caddyfile copy the following
```
{
    # Global options block. Entirely optional, https is on by default
    # Optional email key for lets encrypt
    email YOUREMAIL
    # Optional staging lets encrypt for testing. Comment out for production.
    #acme_ca https://acme-staging-v02.api.letsencrypt.org/directory
}
YOURDOMAIN.COM {
    reverse_proxy hdns_proxy:80
}
*.YOURDOMAIN.COM {
    reverse_proxy hdns_proxy:80
}
```
3. Replace `YOUREMAIL` with your email address and `YOURDOMAIN.COM` with your domain
4. Copy the `docker-compose.yml` file into a directory in your home folder
5. Create a `config.yaml` file within the same directory as your `docker-compose.yml` file, copy the contents from the [pre-build config file](https://github.com/shrunbr/hdns_proxy/blob/master/config_example.yaml) and edit accordingly
6. Under `services:hdns_proxy:volumes` replace `<PATH_TO_CONFIG>` with the path to the new `config.yaml` file
7. Run `docker network create web`
8. Inside the directory where `docker-compose.yml` lives, run `docker-compose up -d`
9. Ensure that the containers are running `docker ps -a`

## Running hdns_proxy with Caddy & Cloudflare

As many of us do, we use Cloudflare for our public DNS hosting. If you are going to use Cloudflare to host the public DNS for the domain that you are going to run hdns_proxy under, I would suggest these extra steps.

1. [Generate a Cloudflare API token](https://developers.cloudflare.com/api/tokens/create) with `Edit Zone DNS` permissions for the domain you will use hdns_proxy with. Be sure to **SAVE** the token after you generate it.
2. Create a `caddydocker/` folder within your home directory
3. Inside that `caddydocker/` folder, create a file named `Dockerfile` and paste the contents below
```
FROM caddy:builder AS builder

RUN xcaddy build  --with github.com/caddy-dns/cloudflare

FROM caddy:latest

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```
4. Build the caddy-cloudflare image using `docker build -t caddy:cloudflare .`
5. Inside the same directory (or a new one) create a `docker-compose.yml` file and paste the contents from the [pre-built file](https://github.com/shrunbr/hdns_proxy/blob/master/docker-compose.yml) into yours.
6. Replace the image under `services:caddy:` with `caddy:cloudflare` instead of `caddy:alpine`
7. Create a Caddyfile at `/opt/caddy/Caddyfile`
8. Paste the contents below into that Caddyfile
```
{
    # Global options block. Entirely optional, https is on by default
    # Optional email key for lets encrypt
    email YOUREMAIL
    # Optional staging lets encrypt for testing. Comment out for production.
    #acme_ca https://acme-staging-v02.api.letsencrypt.org/directory
    acme_dns cloudflare CLOUDFLARE_API_TOKEN
}
YOURDOMAIN.COM {
    reverse_proxy hdns_proxy:80
}
*.YOURDOMAIN.COM {
    reverse_proxy hdns_proxy:80
}
```
9. Replace `YOUREMAIL` with your email address, `CLOUDFLARE_API_TOKEN` with the token we generated at Step 1, `YOURDOMAIN.COM` with your domain
10. Create a `config.yaml` file within the same directory as your `docker-compose.yml` file, copy the contents from the [pre-build config file](https://github.com/shrunbr/hdns_proxy/blob/master/config_example.yaml) and edit accordingly
11. Under `services:hdns_proxy:volumes` replace `<PATH_TO_CONFIG>` with the path to the new `config.yaml` file
12. Run `docker network create web`
13. Run `docker-compose up -d` from the directory where `docker-compose.yml` lives
14. Ensure the containers are running `docker ps -a`

## Nested Subdomains

If you wish to use Nested Subdomains with hdns_proxy, just add additional sections to your `Caddyfile` as seen below.

Lets say this is my `Caddyfile`
```
{
    # Global options block. Entirely optional, https is on by default
    # Optional email key for lets encrypt
    email shrunbr@shrunbr.dev
    # Optional staging lets encrypt for testing. Comment out for production.
    #acme_ca https://acme-staging-v02.api.letsencrypt.org/directory
    acme_dns cloudflare <CLOUDFLARE_API_KEY>
}
hdns.co {
    reverse_proxy hdns_proxy:80
}
*.hdns.co {
    reverse_proxy hdns_proxy:80
}
```

At the bottom of this file I want to allow up to 3 layers of subdomain. To do so, I'll add the following to my `Caddyfile`.
```
http://*.*.hdns.co {
    reverse_proxy hdns_proxy:80
}
http://*.*.*.hdns.co {
    reverse_proxy hdns_proxy:80
}
```

Your probably wondering, why does it say `http://` in front? Can't we secure it with SSL? No we can't. No browser or trusted SSL certificate provider will issue wildcard domains that deep. 