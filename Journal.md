# What was done...

I will try to keep note of the changes we did.

Merret, 2020-04-28

nginx proxy for workspace

* Increase nginx timeout (`keepalive_timeout`) from 65 zo 600c (by mounting an additional config file, into `/etc/nginx/nginx.conf`)
* Increase nginx version from `nginx:latest` which was 1.17.4 at the time, to `nginx:1.17.10`.