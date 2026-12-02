# Networking Mini-Lab

Hands-on practice with dig, curl, ss and ping on Ubuntu 22.04 (WSL2).

## 1. DNS with dig
Command: `dig example.com`
- Status NOERROR, A record returned two IP addresses (104.20.23.154, 172.66.147.243).
- TTL was 28 seconds: how long the answer can be cached.
- Answered by a local DNS forwarder on port 53 over UDP in about 30 ms.

## 2. HTTP with curl
- `curl -I https://example.com` returned HTTP/2 200 with headers; the response was served from Cloudflare's cache.
- A missing page returned 404; `curl -I http://github.com` returned 301 with a Location header pointing to HTTPS.
- `curl -v` showed the full sequence: TCP connect to port 443, TLS 1.3 handshake, certificate for example.com, then the HTTP request and response.

## 3. Ports with ss
- Started `python3 -m http.server 8000` and ran `ss -tulpn | grep 8000`: the port was in LISTEN state, owned by python3.
- Starting a second server failed with "Address already in use". I found the process with ss, stopped it, and confirmed the port was free.
- `curl localhost` (port 80) gave "Connection refused" because nothing listens there; `curl -I localhost:8000` returned 200.

## 4. Connectivity with ping
- `ping 8.8.8.8` and `ping google.com`: 0% packet loss, about 9-10 ms.
- `ping not-a-real-site.invalid`: "Name or service not known", a DNS failure rather than a network failure.

## What I learned
- Ping by IP vs by name separates network problems from DNS problems.
- "Connection refused" means nothing is listening; a timeout would point to a firewall or routing problem.
