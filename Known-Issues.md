## Namebase (hdns.io) DNS Server Usage

When using Namebase's DNS servers as resolvers for your proxy, you may start to experience 500 errors. 

Why? I honestly couldn't tell you, for whatever reason it just stops returning a valid response on some names after awhile. 

The workaround for this is to spin up your own node and have it resolve DNS for your proxy. The documentation for this can be found at [https://hsd-dev.org/](https://hsd-dev.org/).