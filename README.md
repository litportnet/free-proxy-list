[![Litport free proxies: latest published counts, protocol chart, API and SDKs](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/banner.svg)](https://litport.net/free-proxy)

# Free proxy list by Litport

[Browse the live Litport free proxy list](https://litport.net/free-proxy).

Free HTTP, SOCKS4 and SOCKS5 proxies, re-checked every few minutes, with latency, uptime, anonymity and country for every proxy. The lists in this repository refresh every 5 minutes and mirror the litport.net free proxy list and API.

<!-- STATS:START -->
**The proxy files refresh every 5 minutes on the [`live`](https://github.com/litportnet/free-proxy-list/tree/live) branch, and every download link on this page points there.**

This page is the daily snapshot taken at 2026-12-25 04:33 UTC: 2786 working proxies from 111 countries, each checked within the 30 minutes before it was taken. Its prose is fixed until the next daily snapshot, so use the counts in the table below — they are read live from the `live` branch and update with the files.
<!-- STATS:END -->

![total](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Ftotal.json)
![http](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fhttp.json)
![socks4](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fsocks4.json)
![socks5](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fsocks5.json)
![countries](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fcountries.json)
![updated](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fupdated.json)
![status](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Fmain%2Fproxies%2Fbadges%2Fstatus.json)
![stars](https://img.shields.io/github/stars/litportnet/free-proxy-list)
![license](https://img.shields.io/badge/license-MIT%20%2F%20CC0-blue)

## For developers and coding agents

Use the [snapshot API](https://litport.net/api/free-proxy/snapshot?checkedWithinMin=30) for a machine-readable JSON envelope with `generatedAt`, `count`, `totalCount`, `truncated`, and `proxies`. Reject truncated snapshots when you need a complete list, and check each proxy’s timestamp before use. The [API contract](https://litport.net/docs/free-proxy-api) and [repository schema](SCHEMA.md) describe their respective field names.

For application integration, the [JavaScript, TypeScript and Python SDK](https://github.com/litportnet/free-proxy-sdk) provides filtering and selection plus a CLI with JSON, CSV and TXT output. These lists supply proxy addresses; your HTTP client or browser must be configured to use the selected proxy.

## Download

<!-- DOWNLOADS:START -->
| List | Count (live) | .txt | .json | .csv | Browse online |
|---|---|---|---|---|---|
| All | ![total](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Ftotal.json) | [.txt](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/all.txt) | [.json](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/all.json) | [.csv](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/all.csv) | [View All proxies](https://litport.net/free-proxy?utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=table-all&checkedWithinMin=30) |
| HTTP | ![http](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fhttp.json) | [.txt](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/http.txt) | [.json](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/http.json) | [.csv](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/http.csv) | [View HTTP proxies](https://litport.net/free-proxy?utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=table-http&protocol=http&checkedWithinMin=30) |
| HTTPS (CONNECT) | ![https](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fhttps.json) | [.txt](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/https.txt) | [.json](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/https.json) | [.csv](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/https.csv) | [View HTTPS (CONNECT) proxies](https://litport.net/free-proxy?utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=table-https&list=https&checkedWithinMin=30) |
| SOCKS4 | ![socks4](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fsocks4.json) | [.txt](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/socks4.txt) | [.json](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/socks4.json) | [.csv](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/socks4.csv) | [View SOCKS4 proxies](https://litport.net/free-proxy?utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=table-socks4&protocol=socks4&checkedWithinMin=30) |
| SOCKS5 | ![socks5](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fsocks5.json) | [.txt](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/socks5.txt) | [.json](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/socks5.json) | [.csv](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/socks5.csv) | [View SOCKS5 proxies](https://litport.net/free-proxy?utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=table-socks5&protocol=socks5&checkedWithinMin=30) |
| Fast (<1 s) | ![fast](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Ffast.json) | [.txt](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/fast.txt) | [.json](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/fast.json) | [.csv](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/fast.csv) | [View Fast (<1 s) proxies](https://litport.net/free-proxy?utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=table-fast&list=fast&checkedWithinMin=30) |
| Stable (7-day uptime ≥ 90%) | ![stable](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fstable.json) | [.txt](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/stable.txt) | [.json](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/stable.json) | [.csv](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/stable.csv) | [View Stable (7-day uptime ≥ 90%) proxies](https://litport.net/free-proxy?utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=table-stable&list=stable&checkedWithinMin=30) |
| Anonymous+Elite | ![anonymous](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fanonymous.json) | [.txt](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/anonymous.txt) | [.json](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/anonymous.json) | [.csv](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/anonymous.csv) | [View Anonymous+Elite proxies](https://litport.net/free-proxy?utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=table-anonymous&list=anonymous&checkedWithinMin=30) |
| United States | ![countries/us](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flitportnet%2Ffree-proxy-list%2Flive%2Fproxies%2Fbadges%2Fcountries%2Fus.json) | [.txt](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/countries/us/all.txt) | [.json](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/countries/us/all.json) | [.csv](https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/countries/us/all.csv) | [View United States proxies](https://litport.net/free-proxy?utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=table-us&country=us&checkedWithinMin=30) |
<!-- DOWNLOADS:END -->

```bash
curl -fsSL https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/all.txt -o all.txt
```

```bash
curl -fsSL https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/http.txt -o http.txt
```

```bash
curl -fsSL https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/socks5.txt -o socks5.txt
```

### Which URL should I use?

| Source | Freshness | Notes |
|---|---|---|
| `raw.githubusercontent.com/.../live/...` | Updates within ~5 minutes of each publish | Send `If-None-Match`/`If-Modified-Since` and poll at most once every 5 minutes |
| `cdn.jsdelivr.net/gh/litportnet/free-proxy-list@live/proxies/<file>` | Up to 12 hours behind | Unlimited bandwidth; fine for a daily fetch, not for polling |
| Release assets on `main` (`proxies-YYYY-MM-DD.tar.gz`) | Permanent | Use these to pin a specific date |

`live` is a single rewritten commit, published fresh every 5 minutes: its SHA changes on every publish, so pin release assets or a `main` snapshot, never a `live` commit SHA. Forks of `live` will not fast-forward.

## Quick start

Use a proxy from the list with `curl`, failing fast instead of hanging on a dead one:

```bash
curl --fail --max-time 10 --proxy http://$(head -1 proxies/http.txt) https://example.com
curl --fail --max-time 10 --proxy socks5h://$(head -1 proxies/socks5.txt) https://example.com
```

Lists are sorted best-first, so `head -1` is a reasonable "best proxy right now" pick.

Python (`requests`), loading the richer `all.json` and picking the first entry:

```python
import requests

proxies = requests.get("https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/all.json").json()
best = proxies[0]
print(best["url"], best["latency_ms"], best["country"])
```

Node (`fetch`):

```js
const proxies = await (await fetch('https://raw.githubusercontent.com/litportnet/free-proxy-list/live/proxies/all.json')).json()
const best = proxies[0]
console.log(best.url, best.latency_ms, best.country)
```

Full runnable versions: [examples/curl.sh](examples/curl.sh), [examples/python_requests.py](examples/python_requests.py), [examples/node_fetch.mjs](examples/node_fetch.mjs).

## How we check

<!-- VERIFICATION:START -->
- **HTTP verification endpoint:** HTTP verification endpoint through the proxy
- **Attempts:** 2 (10 s, 5 s) for proxies seen alive before, 1 (8 s) for new candidates
- **Pass criterion:** 2xx response with a JSON body containing a public IPv4 exit address
- **Anonymity method:** response headers echoed by the verification endpoint are scanned for the checker's IP (transparent) and for Via/X-Forwarded-For/Forwarded/Proxy-Connection (anonymous); neither = elite; no headers block = unknown
- **HTTPS method:** HTTPS request to the verification endpoint through the proxy with certificate verification
- **Re-check cadence:** every ~10 minutes while alive
- **Publish gate:** alive and checked within max_age_min
- **Uptime:** share of checks that succeeded in the trailing 24 h / 7 d; uptime_7d is null under 50 checks
<!-- VERIFICATION:END -->

## Fields

| Field | Meaning |
|---|---|
| `protocol` | `http`, `socks4` or `socks5` |
| `ip`, `port` | Connect to the proxy at `ip:port` |
| `url` | `protocol://ip:port`, ready to hand to most HTTP clients |
| `anonymity` | `transparent`, `anonymous`, `elite` or `unknown` (method above) |
| `https` | Whether this HTTP proxy tunnels an HTTPS request (`CONNECT`) with the origin certificate intact — not TLS to the proxy itself. `null` when not yet measured |
| `latency_ms` | Round-trip time of the last successful check, in milliseconds |
| `latency_median_ms` | Median latency from the recent successful-check window, or `null` when unavailable |
| `uptime_24h`, `uptime_7d` | Share of checks that succeeded in the trailing 24 hours / 7 days. `uptime_7d` is `null` under 50 checks |
| `checks_7d` | Number of checks the 7-day uptime is based on |
| `exit_ip`, `exit_shared` | The IP address the judge saw, and how many proxies in this snapshot share it (NAT/rotating gateways) |
| `country`, `region`, `city`, `timezone` | Geolocation of the exit IP, lowercase ISO-2 country code |
| `asn`, `asn_org` | Autonomous system number and organisation of the exit IP |
| `sources_count` | Number of independent lists this proxy was seen on |
| `first_seen`, `last_checked` | ISO 8601 UTC timestamps |

Full type reference and null rules: [SCHEMA.md](SCHEMA.md).

Per-country files live under `proxies/countries/<cc>/`, `<cc>` lowercase ISO-2. A missing file means "no proxies of that kind right now", not an error — 404 it and move on.

## Live API

No API key required:

```
https://litport.net/api/free-proxy?limit=50&sortBy=pingAt_desc&utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=api-example
https://litport.net/api/free-proxy?protocol=socks5&country=us&utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=api-example-2
```

Full reference: [litport.net/docs/free-proxy-api](https://litport.net/docs/free-proxy-api)

## Use it from code

The [litportnet/free-proxy-sdk](https://github.com/litportnet/free-proxy-sdk) client libraries
provide cached snapshot fetching, filtering, and proxy URL helpers. Install JavaScript with
[`npm i @litportnet/free-proxy-sdk`](https://www.npmjs.com/package/@litportnet/free-proxy-sdk) or
Python with [`pip install litportnet-free-proxy-sdk`](https://pypi.org/project/litportnet-free-proxy-sdk/).

## When a free proxy is not enough

Free proxies are shared, unauthenticated and can disappear mid-session. Use them only for short, low-stakes testing. **Never trust a free proxy with credentials, API keys, cookies, personal data, payment data, or other sensitive information.** For real work, choose [affordable Litport proxies](https://litport.net/?utm_source=github&utm_medium=repo&utm_campaign=free-proxy-list&utm_content=cta).

## FAQ

**Is using a proxy list legal?** Proxies themselves are legal in most jurisdictions. What you do through one can still break a law or a site's terms — the proxy does not change that. Follow the target site's rules and your local law.

**What is a proxy list used for?** Web scraping, ad verification, geo-testing, QA against region-locked content and general traffic anonymization are the common uses. A free list is best for short, low-stakes tasks.

**How do I check a proxy list?** Send a real request through each entry to a known HTTP verification endpoint and require a valid response within a timeout; see "How we check" above for the exact method this repository uses.

**Why do free proxies stop working?** Most are open by accident (misconfigured devices, forgotten test servers) or run by volunteers with no SLA. Operators reboot, ISPs reassign IPs, and abuse gets addresses blocked — turnover is normal, which is why this list re-checks every proxy instead of publishing once.

**HTTP vs HTTPS vs SOCKS — what's the difference?** HTTP proxies forward plain HTTP requests and can also tunnel HTTPS via `CONNECT` (that's what `https: true` means here). SOCKS4/SOCKS5 work at a lower level and can carry any TCP traffic; SOCKS5 additionally supports UDP and authentication.

## All countries

<!-- COUNTRIES:START -->
<details><summary>All countries (111)</summary>

| Country | Count | Link |
|---|---|---|
| us | 864 | [all.txt](proxies/countries/us/all.txt) |
| id | 344 | [all.txt](proxies/countries/id/all.txt) |
| tr | 200 | [all.txt](proxies/countries/tr/all.txt) |
| in | 80 | [all.txt](proxies/countries/in/all.txt) |
| br | 77 | [all.txt](proxies/countries/br/all.txt) |
| th | 68 | [all.txt](proxies/countries/th/all.txt) |
| mx | 65 | [all.txt](proxies/countries/mx/all.txt) |
| bd | 62 | [all.txt](proxies/countries/bd/all.txt) |
| co | 60 | [all.txt](proxies/countries/co/all.txt) |
| ru | 55 | [all.txt](proxies/countries/ru/all.txt) |
| ph | 54 | [all.txt](proxies/countries/ph/all.txt) |
| kh | 38 | [all.txt](proxies/countries/kh/all.txt) |
| pk | 37 | [all.txt](proxies/countries/pk/all.txt) |
| nl | 36 | [all.txt](proxies/countries/nl/all.txt) |
| ua | 36 | [all.txt](proxies/countries/ua/all.txt) |
| vn | 34 | [all.txt](proxies/countries/vn/all.txt) |
| ve | 29 | [all.txt](proxies/countries/ve/all.txt) |
| de | 28 | [all.txt](proxies/countries/de/all.txt) |
| zw | 28 | [all.txt](proxies/countries/zw/all.txt) |
| ke | 28 | [all.txt](proxies/countries/ke/all.txt) |
| ec | 25 | [all.txt](proxies/countries/ec/all.txt) |
| ar | 23 | [all.txt](proxies/countries/ar/all.txt) |
| np | 23 | [all.txt](proxies/countries/np/all.txt) |
| sy | 22 | [all.txt](proxies/countries/sy/all.txt) |
| eg | 20 | [all.txt](proxies/countries/eg/all.txt) |
| pl | 17 | [all.txt](proxies/countries/pl/all.txt) |
| ir | 17 | [all.txt](proxies/countries/ir/all.txt) |
| ca | 16 | [all.txt](proxies/countries/ca/all.txt) |
| cl | 16 | [all.txt](proxies/countries/cl/all.txt) |
| jp | 15 | [all.txt](proxies/countries/jp/all.txt) |
| cn | 15 | [all.txt](proxies/countries/cn/all.txt) |
| bg | 15 | [all.txt](proxies/countries/bg/all.txt) |
| do | 15 | [all.txt](proxies/countries/do/all.txt) |
| za | 15 | [all.txt](proxies/countries/za/all.txt) |
| hk | 13 | [all.txt](proxies/countries/hk/all.txt) |
| cm | 13 | [all.txt](proxies/countries/cm/all.txt) |
| ro | 13 | [all.txt](proxies/countries/ro/all.txt) |
| pe | 13 | [all.txt](proxies/countries/pe/all.txt) |
| sg | 12 | [all.txt](proxies/countries/sg/all.txt) |
| fr | 12 | [all.txt](proxies/countries/fr/all.txt) |
| ly | 12 | [all.txt](proxies/countries/ly/all.txt) |
| ch | 11 | [all.txt](proxies/countries/ch/all.txt) |
| my | 11 | [all.txt](proxies/countries/my/all.txt) |
| se | 9 | [all.txt](proxies/countries/se/all.txt) |
| py | 9 | [all.txt](proxies/countries/py/all.txt) |
| lv | 8 | [all.txt](proxies/countries/lv/all.txt) |
| kr | 7 | [all.txt](proxies/countries/kr/all.txt) |
| gb | 7 | [all.txt](proxies/countries/gb/all.txt) |
| es | 7 | [all.txt](proxies/countries/es/all.txt) |
| it | 7 | [all.txt](proxies/countries/it/all.txt) |
| hn | 7 | [all.txt](proxies/countries/hn/all.txt) |
| au | 6 | [all.txt](proxies/countries/au/all.txt) |
| tw | 6 | [all.txt](proxies/countries/tw/all.txt) |
| cz | 6 | [all.txt](proxies/countries/cz/all.txt) |
| fi | 5 | [all.txt](proxies/countries/fi/all.txt) |
| al | 5 | [all.txt](proxies/countries/al/all.txt) |
| hu | 5 | [all.txt](proxies/countries/hu/all.txt) |
| ps | 5 | [all.txt](proxies/countries/ps/all.txt) |
| tz | 5 | [all.txt](proxies/countries/tz/all.txt) |
| lt | 4 | [all.txt](proxies/countries/lt/all.txt) |
| cy | 4 | [all.txt](proxies/countries/cy/all.txt) |
| md | 4 | [all.txt](proxies/countries/md/all.txt) |
| am | 4 | [all.txt](proxies/countries/am/all.txt) |
| kg | 4 | [all.txt](proxies/countries/kg/all.txt) |
| at | 3 | [all.txt](proxies/countries/at/all.txt) |
| sa | 3 | [all.txt](proxies/countries/sa/all.txt) |
| iq | 3 | [all.txt](proxies/countries/iq/all.txt) |
| bo | 3 | [all.txt](proxies/countries/bo/all.txt) |
| rs | 3 | [all.txt](proxies/countries/rs/all.txt) |
| mn | 3 | [all.txt](proxies/countries/mn/all.txt) |
| ng | 3 | [all.txt](proxies/countries/ng/all.txt) |
| bi | 3 | [all.txt](proxies/countries/bi/all.txt) |
| ug | 3 | [all.txt](proxies/countries/ug/all.txt) |
| gt | 3 | [all.txt](proxies/countries/gt/all.txt) |
| km | 3 | [all.txt](proxies/countries/km/all.txt) |
| tm | 2 | [all.txt](proxies/countries/tm/all.txt) |
| sn | 2 | [all.txt](proxies/countries/sn/all.txt) |
| af | 2 | [all.txt](proxies/countries/af/all.txt) |
| ge | 2 | [all.txt](proxies/countries/ge/all.txt) |
| la | 2 | [all.txt](proxies/countries/la/all.txt) |
| pr | 2 | [all.txt](proxies/countries/pr/all.txt) |
| pg | 1 | [all.txt](proxies/countries/pg/all.txt) |
| dk | 1 | [all.txt](proxies/countries/dk/all.txt) |
| be | 1 | [all.txt](proxies/countries/be/all.txt) |
| hr | 1 | [all.txt](proxies/countries/hr/all.txt) |
| ee | 1 | [all.txt](proxies/countries/ee/all.txt) |
| mg | 1 | [all.txt](proxies/countries/mg/all.txt) |
| ni | 1 | [all.txt](proxies/countries/ni/all.txt) |
| uy | 1 | [all.txt](proxies/countries/uy/all.txt) |
| ba | 1 | [all.txt](proxies/countries/ba/all.txt) |
| cr | 1 | [all.txt](proxies/countries/cr/all.txt) |
| mz | 1 | [all.txt](proxies/countries/mz/all.txt) |
| bt | 1 | [all.txt](proxies/countries/bt/all.txt) |
| mm | 1 | [all.txt](proxies/countries/mm/all.txt) |
| bw | 1 | [all.txt](proxies/countries/bw/all.txt) |
| ls | 1 | [all.txt](proxies/countries/ls/all.txt) |
| az | 1 | [all.txt](proxies/countries/az/all.txt) |
| ne | 1 | [all.txt](proxies/countries/ne/all.txt) |
| gq | 1 | [all.txt](proxies/countries/gq/all.txt) |
| ws | 1 | [all.txt](proxies/countries/ws/all.txt) |
| pa | 1 | [all.txt](proxies/countries/pa/all.txt) |
| cd | 1 | [all.txt](proxies/countries/cd/all.txt) |
| sb | 1 | [all.txt](proxies/countries/sb/all.txt) |
| sl | 1 | [all.txt](proxies/countries/sl/all.txt) |
| ye | 1 | [all.txt](proxies/countries/ye/all.txt) |
| xk | 1 | [all.txt](proxies/countries/xk/all.txt) |
| mw | 1 | [all.txt](proxies/countries/mw/all.txt) |
| mo | 1 | [all.txt](proxies/countries/mo/all.txt) |
| uz | 1 | [all.txt](proxies/countries/uz/all.txt) |
| sk | 1 | [all.txt](proxies/countries/sk/all.txt) |
| gm | 1 | [all.txt](proxies/countries/gm/all.txt) |

</details>
<!-- COUNTRIES:END -->

## Safety and disclaimer

- Proxy operators can see and, on plain HTTP, modify your traffic. **Never trust a free proxy with credentials, API keys, cookies, personal data, payment data, or other sensitive information.**
- These are volunteer/incidental infrastructure, not a service with an SLA. Proxies churn constantly — re-fetch the list before each use rather than caching it.
- Provided as-is, with no warranty. Using a proxy does not exempt you from the target site's terms, GitHub's [Acceptable Use Policies](https://docs.github.com/site-policy/acceptable-use-policies/github-acceptable-use-policies), or local law.
- **Takedown route:** if an IP in this list is yours and you want it removed, open a ["dead proxy" issue](https://github.com/litportnet/free-proxy-list/issues/new?template=dead-proxy.yml) with the IP — we remove it.
- **History policy:** `live` is force-pushed and rewritten every 5 minutes and has no usable history. `main` gets one snapshot commit a day at 04:30 UTC. Pin a release asset (`proxies-YYYY-MM-DD.tar.gz`) if you need a specific date.

## License

Code (this repository's scripts, workflows and templates) is [MIT licensed](LICENSE). The proxy data itself is released under [CC0-1.0](LICENSE-DATA) (public domain) — attribution is appreciated but not required; a link back to [litport.net](https://litport.net/free-proxy) helps others find fresher data.

---

If this list is useful, a star helps other people find it. ⭐
