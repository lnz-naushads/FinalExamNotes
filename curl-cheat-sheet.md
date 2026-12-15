╔════════════════════════════════════════════════════════════════════╗
║  CURL CHEAT SHEET                                                  ║
║  mylinux.work                                                      ║
╚════════════════════════════════════════════════════════════════════╝

## Overview

curl command reference for API testing, file transfers, and HTTP debugging. Covers request methods, headers, authentication, cookies, certificates, proxies, timeouts, and response parsing. All examples tested on curl 7.68+.

---

## Basic Requests

```bash
# simple GET
curl https://api.example.com/status

# follow redirects
curl -L https://example.com

# verbose output (show request/response headers)
curl -v https://api.example.com/status

# silent mode (no progress bar)
curl -s https://api.example.com/status

# save output to file
curl -o output.json https://api.example.com/data

# show response headers only
curl -sI https://api.example.com/status

# show headers + body together
curl -sD - https://api.example.com/status

# suppress errors in silent mode
curl -sS https://api.example.com/status

# get only the HTTP status code
curl -s -o /dev/null -w '%{http_code}' https://api.example.com/status
```

---

## HTTP Methods

```bash
# POST with form data
curl -X POST -d 'username=admin&password=secret' https://api.example.com/login

# POST JSON
curl -X POST -H 'Content-Type: application/json' \
  -d '{"name":"server01","role":"web"}' https://api.example.com/hosts

# PUT (full update)
curl -X PUT -H 'Content-Type: application/json' \
  -d '{"name":"server01","role":"app"}' https://api.example.com/hosts/1

# PATCH (partial update)
curl -X PATCH -H 'Content-Type: application/json' \
  -d '{"role":"db"}' https://api.example.com/hosts/1

# DELETE
curl -X DELETE https://api.example.com/hosts/1

# HEAD (headers only, no body)
curl -I https://api.example.com/status

# POST form data (URL-encoded, explicit)
curl -X POST --data-urlencode 'query=SELECT * FROM users' https://api.example.com/sql

# POST file upload (single file)
curl -X POST -F 'file=@/path/to/report.csv' https://api.example.com/upload

# multipart form with fields + file
curl -X POST \
  -F 'name=backup' \
  -F 'env=production' \
  -F 'file=@/tmp/db-dump.sql.gz' \
  https://api.example.com/uploads

# POST raw binary data
curl -X POST --data-binary @image.png \
  -H 'Content-Type: image/png' https://api.example.com/images

# POST reading data from stdin
echo '{"key":"value"}' | curl -X POST -H 'Content-Type: application/json' -d @- https://api.example.com/data
```

---

## Headers

```bash
# set custom header
curl -H 'X-Request-ID: abc-123' https://api.example.com/status

# multiple headers
curl -H 'Accept: application/json' -H 'X-API-Version: 2' https://api.example.com/data

# set User-Agent
curl -A 'MyApp/1.0' https://api.example.com/status

# set Accept header
curl -H 'Accept: application/xml' https://api.example.com/data

# set Content-Type
curl -H 'Content-Type: application/json' -d '{}' https://api.example.com/data

# show response headers in output
curl -sD - -o /dev/null https://api.example.com/status

# dump response headers to file
curl -D headers.txt -o body.json https://api.example.com/data

# send empty header (override default)
curl -H 'Expect:' -d @large-file.json https://api.example.com/upload

# remove default header
curl -H 'User-Agent:' https://api.example.com/status
```

---

## Authentication

```bash
# basic auth (user:password)
curl -u admin:secret https://api.example.com/protected

# basic auth (prompt for password)
curl -u admin https://api.example.com/protected

# bearer token
curl -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIs...' https://api.example.com/data

# digest auth
curl --digest -u admin:secret https://api.example.com/protected

# use .netrc file for credentials
curl --netrc https://api.example.com/data
# ~/.netrc format: machine api.example.com login admin password secret

# use specific netrc file
curl --netrc-file /path/to/.netrc https://api.example.com/data

# client certificate auth
curl --cert client.pem --key client-key.pem https://api.example.com/data

# client cert with passphrase
curl --cert client.pem:passphrase --key client-key.pem https://api.example.com/data

# AWS SigV4 (curl 7.75+)
curl --aws-sigv4 "aws:amz:us-east-1:s3" -u "$AWS_ACCESS_KEY:$AWS_SECRET_KEY" \
  https://s3.us-east-1.amazonaws.com/my-bucket/
```

---

## Cookies

```bash
# send a cookie
curl -b 'session=abc123' https://example.com/dashboard

# send multiple cookies
curl -b 'session=abc123; lang=en' https://example.com/dashboard

# save cookies to file (Netscape format)
curl -c cookies.txt https://example.com/login -d 'user=admin&pass=secret'

# load cookies from file
curl -b cookies.txt https://example.com/dashboard

# cookie jar (load + save in one call)
curl -b cookies.txt -c cookies.txt https://example.com/dashboard

# login then access protected page (two-step)
curl -c cookies.txt -d 'user=admin&pass=secret' https://example.com/login
curl -b cookies.txt https://example.com/admin
```

---

## SSL/TLS

```bash
# ignore certificate errors (insecure — dev/test only)
curl -k https://self-signed.example.com/api

# specify CA certificate bundle
curl --cacert /etc/ssl/certs/ca-bundle.crt https://api.example.com/data

# client certificate + key
curl --cert client.pem --key client-key.pem https://api.example.com/data

# client cert from PKCS#12
curl --cert-type P12 --cert client.p12:password https://api.example.com/data

# show remote server certificate chain
curl -vI https://example.com 2>&1 | grep -A 6 'Server certificate'

# force TLS 1.2
curl --tlsv1.2 https://api.example.com/data

# force TLS 1.3
curl --tlsv1.3 https://api.example.com/data

# show TLS handshake details
curl -v --tlsv1.2 https://api.example.com/data 2>&1 | grep -i 'SSL\|TLS'

# pin a certificate public key
curl --pinnedpubkey 'sha256//YhKJG...' https://api.example.com/data

# specify cipher suites
curl --ciphers 'ECDHE-RSA-AES256-GCM-SHA384' https://api.example.com/data
```

---

## Timeouts and Retries

```bash
# connection timeout (seconds)
curl --connect-timeout 5 https://api.example.com/status

# max total time for the request
curl --max-time 30 https://api.example.com/slow-endpoint

# both together
curl --connect-timeout 5 --max-time 30 https://api.example.com/data

# retry on transient errors (5xx, connection failures)
curl --retry 3 https://api.example.com/status

# retry with delay between attempts (seconds)
curl --retry 3 --retry-delay 2 https://api.example.com/status

# max total time for all retries
curl --retry 5 --retry-max-time 60 https://api.example.com/status

# retry on all errors (including 4xx)
curl --retry 3 --retry-all-errors https://api.example.com/status

# expect 100-continue timeout
curl --expect100-timeout 2 -d @large.json https://api.example.com/upload

# speed limit — abort if below 1000 bytes/sec for 10 seconds
curl --speed-limit 1000 --speed-time 10 https://example.com/largefile.tar.gz
```

---

## Proxies

```bash
# HTTP proxy
curl -x http://proxy.example.com:8080 https://api.example.com/data

# HTTPS proxy
curl -x https://proxy.example.com:8443 https://api.example.com/data

# SOCKS5 proxy
curl -x socks5://proxy.example.com:1080 https://api.example.com/data

# SOCKS5 with DNS resolution through proxy
curl -x socks5h://proxy.example.com:1080 https://api.example.com/data

# proxy with authentication
curl -x http://proxy.example.com:8080 -U proxyuser:proxypass https://api.example.com/data

# bypass proxy for specific hosts
curl --noproxy 'localhost,127.0.0.1,.internal.com' -x http://proxy:8080 https://api.example.com/data

# use environment variables
export http_proxy=http://proxy:8080
export https_proxy=http://proxy:8080
export no_proxy=localhost,127.0.0.1
curl https://api.example.com/data
```

---

## File Transfer

```bash
# download file
curl -o archive.tar.gz https://example.com/files/archive.tar.gz

# download with server filename (-O)
curl -O https://example.com/files/archive.tar.gz

# download multiple files
curl -O https://example.com/file1.tar.gz -O https://example.com/file2.tar.gz

# resume interrupted download
curl -C - -O https://example.com/files/large-archive.tar.gz

# upload file via PUT
curl -T backup.tar.gz https://storage.example.com/backups/backup.tar.gz

# FTP upload
curl -T backup.sql.gz ftp://ftp.example.com/backups/ -u ftpuser:ftppass

# FTP download
curl -o dump.sql.gz ftp://ftp.example.com/backups/dump.sql.gz -u ftpuser:ftppass

# FTP list directory
curl ftp://ftp.example.com/backups/ -u ftpuser:ftppass

# rate limit download (1 MB/s)
curl --limit-rate 1M -O https://example.com/files/large.iso

# rate limit upload
curl --limit-rate 500K -T backup.tar.gz https://storage.example.com/backups/

# download with progress bar (default for terminal)
curl -# -O https://example.com/files/large.iso

# create parent directories for output
curl --create-dirs -o /tmp/downloads/sub/dir/file.tar.gz https://example.com/file.tar.gz
```

---

## Response Handling

```bash
# get HTTP status code
curl -s -o /dev/null -w '%{http_code}' https://api.example.com/status

# get response time (total)
curl -s -o /dev/null -w '%{time_total}' https://api.example.com/status

# get response size
curl -s -o /dev/null -w '%{size_download}' https://api.example.com/data

# get content type
curl -s -o /dev/null -w '%{content_type}' https://api.example.com/data

# get effective URL (after redirects)
curl -sL -o /dev/null -w '%{url_effective}' https://short.url/abc

# get redirect URL
curl -s -o /dev/null -w '%{redirect_url}' https://example.com/old-page

# multiple write-out variables
curl -s -o /dev/null -w 'code: %{http_code}\ntime: %{time_total}s\nsize: %{size_download} bytes\n' \
  https://api.example.com/status

# pipe JSON response to jq
curl -s https://api.example.com/users | jq '.[] | {name, email}'

# extract specific field from JSON
curl -s https://api.example.com/users/1 | jq -r '.email'

# pretty-print JSON response
curl -s https://api.example.com/data | jq .

# filter JSON array
curl -s https://api.example.com/servers | jq '.[] | select(.status == "active")'

# write output + get status code simultaneously
curl -s -w '\n%{http_code}' https://api.example.com/data | tee >(tail -1 > /tmp/status.txt) | head -n -1
```

---

## Timing and Debugging

```bash
# timing breakdown — DNS, connect, TLS, first byte, total
curl -s -o /dev/null -w '\
  DNS:        %{time_namelookup}s\n\
  Connect:    %{time_connect}s\n\
  TLS:        %{time_appconnect}s\n\
  First byte: %{time_starttransfer}s\n\
  Total:      %{time_total}s\n' \
  https://api.example.com/status

# timing with redirect tracking
curl -sL -o /dev/null -w '\
  Redirects:  %{num_redirects}\n\
  Redirect:   %{time_redirect}s\n\
  Total:      %{time_total}s\n' \
  https://example.com

# full trace to file (hex + ASCII)
curl --trace trace.log https://api.example.com/status

# trace ASCII only (more readable)
curl --trace-ascii trace.log https://api.example.com/status

# verbose output to stderr (for scripting)
curl -v https://api.example.com/status 2>debug.log

# verbose with timestamps (curl 7.61+)
curl -vs --trace-time https://api.example.com/status 2>&1 | head -30

# show only TLS info
curl -v https://api.example.com/status 2>&1 | grep -E '^(\*|>|<).*SSL|TLS'

# debug DNS resolution
curl -v https://api.example.com/status 2>&1 | grep -i 'resolv\|connect'

# resolve to specific IP (bypass DNS)
curl --resolve api.example.com:443:10.0.1.50 https://api.example.com/status

# connect to specific host (useful for testing behind load balancer)
curl --connect-to api.example.com:443:backend1.internal:443 https://api.example.com/status

# log all request/response timing to file
curl -s -w '@/path/to/curl-format.txt' -o /dev/null https://api.example.com/status
# curl-format.txt contains write-out variables, one per line
```

---

## API Testing Patterns

```bash
# health check one-liner (exit code based on HTTP status)
curl -sf -o /dev/null https://api.example.com/health && echo "UP" || echo "DOWN"

# health check with timeout
curl -sf --max-time 5 -o /dev/null https://api.example.com/health || echo "ALERT: service down"

# pagination loop
page=1
while true; do
  response=$(curl -s "https://api.example.com/items?page=$page&per_page=100")
  count=$(echo "$response" | jq '. | length')
  echo "Page $page: $count items"
  [[ "$count" -lt 100 ]] && break
  ((page++))
done

# test multiple endpoints
for endpoint in /health /status /version /metrics; do
  code=$(curl -s -o /dev/null -w '%{http_code}' "https://api.example.com$endpoint")
  printf "%-20s %s\n" "$endpoint" "$code"
done

# upload JSON from file
curl -X POST -H 'Content-Type: application/json' \
  -d @payload.json https://api.example.com/data

# GraphQL query
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"query":"{ users { id name email } }"}' \
  https://api.example.com/graphql | jq .

# GraphQL query from file
curl -s -X POST -H 'Content-Type: application/json' \
  -d @query.json https://api.example.com/graphql | jq .

# compare two API responses
diff <(curl -s https://api.example.com/v1/users | jq -S .) \
     <(curl -s https://api.example.com/v2/users | jq -S .)

# sequential requests with timing
for i in {1..10}; do
  curl -s -o /dev/null -w "Request $i: %{http_code} %{time_total}s\n" \
    https://api.example.com/status
done

# send request with idempotency key
curl -X POST -H 'Content-Type: application/json' \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"amount":1000}' https://api.example.com/payments

# test API with different HTTP versions
curl --http1.1 -sI https://api.example.com/status
curl --http2 -sI https://api.example.com/status
```

---

## Common One-Liners

```bash
# check if URL is up (returns 0 if 2xx)
curl -sf -o /dev/null https://example.com && echo "OK" || echo "FAIL"

# get external IP address
curl -s https://ifconfig.me
curl -s https://api.ipify.org
curl -s https://icanhazip.com

# test redirect chain (show all redirects)
curl -sIL -w '%{url_effective}\n' https://example.com 2>&1 | grep -i 'location\|HTTP/'

# download latest GitHub release asset
curl -sL "https://api.github.com/repos/OWNER/REPO/releases/latest" \
  | jq -r '.assets[0].browser_download_url' \
  | xargs curl -LO

# test CORS headers
curl -sI -H 'Origin: https://app.example.com' https://api.example.com/data \
  | grep -i 'access-control'

# check HTTP/2 support
curl -sI --http2 https://example.com 2>&1 | grep -i 'HTTP/2'

# measure website load time
curl -s -o /dev/null -w 'Total: %{time_total}s\n' https://example.com

# check if gzip is supported
curl -sI -H 'Accept-Encoding: gzip' https://example.com | grep -i 'content-encoding'

# send webhook notification
curl -X POST -H 'Content-Type: application/json' \
  -d '{"text":"Deployment complete"}' https://hooks.slack.com/services/XXX/YYY/ZZZ

# test rate limiting (rapid requests)
for i in {1..20}; do
  curl -s -o /dev/null -w "%{http_code} " https://api.example.com/data
done; echo

# get SSL certificate expiry date
curl -vI https://example.com 2>&1 | grep 'expire date'

# URL-encode a string (curl 7.18+)
curl -s -o /dev/null -w '%{url}' --get --data-urlencode 'q=hello world' https://example.com/search

# fetch and source a script (verify before running in production)
curl -fsSL https://get.example.com/install.sh | bash

# compare response times across regions (using different DNS)
curl --resolve example.com:443:203.0.113.1 -s -o /dev/null -w '%{time_total}\n' https://example.com
curl --resolve example.com:443:198.51.100.1 -s -o /dev/null -w '%{time_total}\n' https://example.com

# batch download with URL pattern
curl -O "https://example.com/files/log-[1-5].txt"

# check DNS-over-HTTPS
curl -s 'https://dns.google/resolve?name=example.com&type=A' | jq .
```

────────────────────────────────────────────────────────────────────
Source: https://mylinux.work/cheat-sheets/curl-cheat-sheet/
License: Free to use and share
────────────────────────────────────────────────────────────────────
