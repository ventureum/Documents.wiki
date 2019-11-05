https://micropyramid.com/blog/letsencrypt-wildcard-subdomain/

use 
```
./certbot-auto certonly --manual -d *.serveo.ventureum.io -d serveo.ventureum.io --agree-tos --manual-public-ip-logging-ok --preferred-challenges dns-01 --server https://acme-v02.api.letsencrypt.org/directory

```