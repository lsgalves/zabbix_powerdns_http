# PowerDNS Authoritative Server by Zabbix Agent 2

## Overview

For Zabbix version: 7.4 and higher.

This template monitors a [PowerDNS Authoritative Server](https://doc.powerdns.com/authoritative/) instance through its built-in webserver, which exposes metrics in Prometheus format at the `/metrics` endpoint.

Unlike the official template, it does **not** require Zabbix Agent on the monitored host. All metrics are retrieved by a single `HTTP agent` master item that polls the endpoint directly, and individual values are extracted from dependent items using Prometheus preprocessing.

This template was tested on:

- PowerDNS Authoritative Server 4.x

## Setup

> See [Zabbix template operation](https://www.zabbix.com/documentation/7.4/manual/config/templates_out_of_the_box/http) for basic instructions.

1. Enable the built-in webserver on the PowerDNS Authoritative Server. Add the following to your configuration (e.g. `/etc/powerdns/pdns.conf`):

   ```ini
   webserver=yes
   webserver-address=0.0.0.0
   webserver-port=8081
   webserver-allow-from=0.0.0.0/0
   ```

   Adjust `webserver-address` and `webserver-allow-from` to the address of your Zabbix server or proxy. Restart PowerDNS after making changes.

2. Verify the endpoint is reachable from the Zabbix server or proxy:

   ```bash
   curl -s http://POWERDNS_HOST:8081/metrics
   ```

3. Import `template_app_powerdns_auth.yaml` into Zabbix (**Data collection → Templates → Import**) and link it to your host.

4. Set the macros `{$PDNS.HOST}`, `{$PDNS.PORT}` and `{$PDNS.SCHEME}` on the host if they differ from the defaults.

## Zabbix configuration

No specific Zabbix configuration is required.

## Author

Leonardo Galves

### Macros used

| Name             | Description                | Default     |
|------------------|----------------------------|-------------|
| `{$PDNS.HOST}`   | PowerDNS webserver host    | `localhost` |
| `{$PDNS.PORT}`   | PowerDNS webserver port    | `8081`      |
| `{$PDNS.SCHEME}` | PowerDNS webserver scheme  | `http`      |

## Template links

There are no template links in this template.

## Discovery rules

There are no discovery rules in this template.

## Items collected

The template collects 102 items. The master item polls the `/metrics` endpoint and all PowerDNS metrics are derived from it as dependent items.

**Zabbix raw items**

- PowerDNS by HTTP (master item, `HTTP agent`, key `pdns.get_metrics`)
- Number of processes (`proc.num[pdns_server]`)

**Query & response traffic**

- UDP/TCP queries and answers (total + IPv4/IPv6 breakdown)
- UDP/TCP answer bytes (total + IPv4/IPv6 breakdown)
- Recursion desired queries, backend queries
- UDP/TCP cookie queries, UDP DO queries
- Response codes: NOERROR, NXDOMAIN, Servfail, unauth packets

**Cache**

- Packet cache hit, miss and size
- Query cache hit, miss and size
- Zone cache hit, miss and size
- Deferred cache/packetcache inserts and lookups

**Latency**

- Latency (average µs)
- Backend latency, cache latency
- Receive latency, send latency

**DNSSEC**

- Signatures made
- Key cache size, signature cache size, meta cache size
- Security status

**DNS update & zone transfers**

- DNS update queries, answers, changes, refused
- Incoming notifications
- XFR queue

**Recursion**

- Recursing answers, recursing questions, recursion unanswered

**Performance & resources**

- CPU user msec, sys msec, iowait, steal
- Real memory usage, fd usage
- Open TCP connections, qsize q
- Uptime, Version
- Corrupt packets, TimedOut packets, Overload drops

**Network errors**

- UDP/UDP6 in errors, noport errors, recvbuf errors, sndbuf errors, csum errors

**Ring buffers**

- Queries, log messages, NOERROR/NXDOMAIN/servfail/unauth queries, remotes and remotes-corrupt ring sizes and capacities

## Triggers

| Name                                          | Expression                                            | Severity |
|-----------------------------------------------|-------------------------------------------------------|----------|
| PowerDNS is not running                       | `last(/.../proc.num[pdns_server])=0`                  | High     |
| PowerDNS is not responding                    | `nodata(/.../pdns.auth_uptime,300)=1`                 | High     |
| PowerDNS: Overload drops detected             | `last(/.../pdns.auth_overload_drops)>0`               | High     |
| PowerDNS: TimedOut packets detected           | `last(/.../pdns.auth_timedout_packets)>0`             | High     |
| PowerDNS: Latency is too high                 | `last(/.../pdns.auth_latency)>=400`                   | Average  |
| PowerDNS: Questions waiting for database is too high | `last(/.../pdns.auth_qsize_q)>=5`              | Average  |
| PowerDNS: Corrupt packets detected for 5m     | `min(/.../pdns.auth_corrupt_packets,5m)>200`          | Warning  |

## References

- [PowerDNS Authoritative Server documentation](https://doc.powerdns.com/authoritative/)
- [PowerDNS metrics endpoint](https://doc.powerdns.com/authoritative/http-api/index.html#metrics-endpoint)
