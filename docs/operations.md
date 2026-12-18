# Operating during an event

The web UI is in German and English (account menu), written for crew members under stress. German is the
default, so these pages name every page and button in both languages: **German** (English). Pages:

| Page (German) | English | What you do there |
|---|---|---|
| **Übersicht** | Overview | Is the relay working? Mode, packets per second, alarms, every VLAN as a key cap with its rate, games with traffic, broadcasts on unknown ports ("Unbekannte Ports" / "Unknown ports"). Updates live. |
| **Spiele** | Games | Search by name or port (`/` focuses the search), switch games on and off. Takes effect immediately; running matches are not affected. |
| a game's page | | Per game: "Wird es gefunden?" ("Can it be found?") walks through the chain (game on → packets arrive → targets → copied) and names the first link that fails. Ports, notes, sources. |
| **Netz** | Network | Switch table VLANs on/off for this event, add, edit or delete networks, see traffic per VLAN, the matrix (which groups see each other). |
| **Spieler** | Players | Who searched for or hosted which game in the last 15 minutes, with network and address. |
| **Port-Finder** | Port finder | Operators: capture discovery traffic of an unknown game and create the game from it ([Game database](game-database.md)). |
| **Verlauf** | History | Every applied configuration with who/when; roll back. Audit log in plain words. |
| **System** | System | Operating mode, engine facts, drop reasons, backup download, link to **Monitoring** (token, SNMP agent, push targets), the logo of your event. |

Roles: **viewer** (see everything), **operator** (switch games, emergency stop, acknowledge alarms, port finder),
**admin** (networks, mode, rollback, accounts, monitoring token).

## Operating modes

| Mode | Engine |
|---|---|
| `active` | relays |
| `observe` | receives and counts, sends nothing — use it next to another relay before switching over |
| `paused` | emergency stop, nothing is relayed |
| `standby` | set automatically when another active Netsession Relay that started earlier is seen |

**Emergency stop** ("Not-Aus") is in the header (operator and up) and asks before it acts.

A rollback under **Verlauf** (History) restores the whole configuration of that revision: games, networks, the
matrix **and the operating mode**. Rolling back to a revision that was applied in `observe` therefore stops the
relaying again; check the mode on **System** afterwards.

## Command line

Everything the UI does is also available on the VM:

```sh
docker compose exec web nsrelay admin games -enabled
docker compose exec web nsrelay admin enable flatout1 flatout2
docker compose exec web nsrelay admin apply -note "FlatOut tournament"
docker compose exec web nsrelay admin revisions
docker compose exec web nsrelay admin rollback 7
docker compose exec engine nsrelay admin status
```

In the container only `/backups` is writable (the root file system is read-only). Commands that write or read a
file therefore take `-` for standard output or input; `-T` keeps Docker from adding a terminal to the stream:

```sh
docker compose exec -T web nsrelay admin export - > relay.yaml        # configuration as YAML
docker compose exec -T web nsrelay admin import - < relay.yaml        # replace it, then: admin apply
docker compose exec -T web nsrelay admin finder-pcap - > capture.pcap # capture of the last port finder session
```

`nsrelay admin init -preset <name> -parent <trunk>` creates a first configuration without the browser. The
presets are examples: `lan` (the default: game servers in VLAN 100, four tables in VLANs 101–104, networks
`10.10.<n>.0/24`, relay address `.250` in each, the one the setup in the browser suggests), `netsession` (the
layout of the Netsession LAN party: game servers, 14 tables, WiFi and orga, relay address `.55`) and `lab` (the
network lab). The usual way is the setup in the browser.

- `init` refuses when a configuration exists already (after the setup in the browser, for example);
  `-force` replaces it.
- A preset starts in the mode `observe`, like the setup: after `admin apply` the relay counts and warns but sends
  nothing. To start relaying: `nsrelay admin mode active`, then `nsrelay admin apply` again.

```sh
docker compose exec web nsrelay admin init -preset lan -parent eth1
docker compose exec web nsrelay admin apply -note "first configuration, observe"
docker compose exec engine nsrelay admin status      # packets arrive? alarms?
docker compose exec web nsrelay admin mode active
docker compose exec web nsrelay admin apply -note "active"
```

## Monitoring

Everything is on the page **System → Monitoring** (admin).

**Pull**
- `GET /api/v1/monitoring` (JSON for a Zabbix HTTP agent item) and `GET /metrics` (Prometheus) need
  `Authorization: Bearer <token>`; without a token they answer 404. Create the token on the monitoring page (shown
  once, only its SHA-256 is stored). Zabbix template:
  [`deploy/zabbix/template_nsrelay.yaml`](https://github.com/Netsession-LAN/Netsession-Relay/blob/main/deploy/zabbix/template_nsrelay.yaml),
  macros `{$NSRELAY.URL}` (e.g. `http://192.0.2.10:8080`) and `{$NSRELAY.TOKEN}` (secret text).
- **SNMP agent** (read-only): v3 authPriv (SHA-256 or SHA-512, plain SHA-1 for older managers; AES-128/256), v2c optional, bound to the management address
  only (the address the web part is bound to, else the one on the interface with the default route). Port 161
  needs `net.ipv4.ip_unprivileged_port_start=161` on the host (`deploy/host/setup.sh` sets it); otherwise use a
  port above 1023, e.g. 1161.
  MIB: [`deploy/snmp/NETSESSION-RELAY-MIB.txt`](https://github.com/Netsession-LAN/Netsession-Relay/blob/main/deploy/snmp/NETSESSION-RELAY-MIB.txt)
  (generated by `nsrelay snmp-mib`). The enterprise number in the OIDs is 32473, the number IANA reserved for
  examples in documentation (RFC 5612): it is not assigned to this project and never collides with a real vendor.
  If your organisation has its own number, change `PEN` in `internal/notify/notify.go` and regenerate the MIB and
  the Zabbix SNMP template (`nsrelay snmp-mib`, `nsrelay snmp-mib -zabbix`).

**Push** (any number of targets, at most 20; each has its own queue, a slow target never slows down the relay)
- **Syslog**: UDP, TCP or TLS; RFC 5424 with structured data `[nsrelay@32473 msgid=… kind=… key=… vlan=…]` or RFC 3164.
- **OpenTelemetry (OTLP)**: gRPC or HTTP/protobuf; metrics every 30 s (cumulative counters from the engine start,
  names `nsrelay.*`) and events as log records (`SeverityNumber` WARN only for opened alarms). Resource
  `service.name=nsrelay`, `host.name` = the name set on the page.
- **SNMP traps/informs**: v2c or v3 (the same algorithms as the agent), notifications `nsRelayAlarmOpened`, `nsRelayAlarmCleared`, `nsRelayAudit`, `nsRelayTest`.

Events: alarms opened and cleared (including `engine_down` after 30 s without engine) and audit entries (every
change). "Testen" ("Test") sends a test message to one target. Secrets (community, passwords, headers) are stored in the
database (so they are part of backups) and never shown in the UI, logs or exports.

The Zabbix template triggers on: web part not answering, engine unreachable, standby, `foreign_relay`, `loop`,
`storm`, `dual_active`, `unknown_beacon`, `vlan_silent`, and a monitoring target that accepts nothing for 2 minutes.

## Security settings

The relay is safe without any of these; a plain `docker compose up -d` needs no variables. They are for setups
that differ from the default. Set them as stack or `.env` variables; `compose.yaml` passes them on.

| Variable | Service | Without a value | Set it when |
|---|---|---|---|
| `NSRELAY_BEACON_KEY` | engine | a random key, created on first start in the engine's state volume (`beacon.key`) | two separately installed relays must recognise each other: give both the same secret (16 characters or more) |
| `NSRELAY_ALLOWED_IFACES` | engine | every interface the configuration names, except the loopback and the interface that carries the host's default route | you want a fixed list (names or patterns such as `ens19`, `ens2*`, comma-separated), or the relay really has to work on the default-route interface. The list is exclusive: name every interface the relay uses, the trunk too |
| `NSRELAY_TRUSTED_PROXIES` | web | forwarding headers are ignored, the client is the TCP peer | the UI runs behind a reverse proxy: its address or network (comma-separated) |
| `NSRELAY_PUBLIC_URL` | web | host of `NSRELAY_OIDC_REDIRECT_URL`, if set | users open the UI under an `https://` name and OIDC is not used |
| `NSRELAY_COOKIE_SECURE` | web | decided per request | `1` forces Secure cookies, `0` switches them off |

**Relay beacons.** Every engine announces itself once a second on each VLAN so that a second relay for the same
ports (a cloned VM, for example) stays quiet instead of doubling every packet. The beacons are signed. A beacon
without a valid signature is ignored, so a participant cannot silence the relay with a forged frame. If such a
beacon concerns ports this relay serves, the alarm `unknown_beacon` ("Unbekanntes Relay-Signal" / "Unknown relay beacon") names the VLAN it
came from: either a second relay with another key (give both the same `NSRELAY_BEACON_KEY`), a relay of an older
version, or a forged frame. Relays that guard each other need clocks within 30 seconds (NTP). A clone of the VM
carries the same key file and is recognised without configuration.

**Interfaces.** The engine, not the web part, decides which interfaces it uses. By default it refuses the
interface with the default route (your management network), both as a trunk and as a single device, and answers
`interface not allowed`. List the interface in `NSRELAY_ALLOWED_IFACES` if you want that — together with every
other interface the relay uses: once the variable is set, only the listed interfaces are allowed.

**Limits.** Rate limits, loop detection and the storm brake cannot be switched off by the configuration: the
engine keeps every limit inside fixed bounds and logs when it corrects a value. The storm brake pauses a rule only
for the VLAN the flood comes from; the same game keeps working from every other VLAN.

**Single sign-on.** With the four variables `NSRELAY_OIDC_ISSUER`, `NSRELAY_OIDC_CLIENT_ID`,
`NSRELAY_OIDC_CLIENT_SECRET` and `NSRELAY_OIDC_REDIRECT_URL` (`https://<your name>/oidc/callback`) the sign-in page
offers single sign-on with any OpenID Connect provider (authorization code flow with PKCE); the local accounts stay
as the emergency login. The role comes from the groups of the account (claim `groups`, in the ID token or from
the userinfo endpoint) and is read again at every sign-in; an account in none of the three groups is refused.

| Variable | Without a value | Meaning |
|---|---|---|
| `NSRELAY_OIDC_NAME` | `SSO` | what the button calls your provider: "Sign in with …" |
| `NSRELAY_OIDC_GROUP_ADMIN` | `relay-admin` | group that gives the role admin |
| `NSRELAY_OIDC_GROUP_OPERATOR` | `relay-operator` | group that gives the role operator |
| `NSRELAY_OIDC_GROUP_VIEWER` | `relay-viewer` | group that gives the role viewer |

Group names are compared without regard to case; with several groups the highest role wins.

**Behind a reverse proxy.** Set `NSRELAY_TRUSTED_PROXIES` to the proxy's address. Only then do `X-Forwarded-For`
(client address in the audit log, login throttling per client) and `X-Forwarded-Proto` (Secure cookies, HSTS)
count. Without it all users behind the proxy share one address for the login throttle.

**Login.** Failed logins are slowed down per client address and account name: three attempts are free, from the
fourth on each one has to wait for a pause that starts at 2 seconds and doubles up to 5 minutes (the sign-in page
then says "Zu viele Anmeldeversuche" / "Too many sign-in attempts"). An attempt counts from the moment it
arrives, so opening many connections at once does not get around the pause. An IPv6 client is counted by its /64
network. Accounts are not locked. A new password ends all sessions of the account. Sessions last 12 hours.
`docker compose exec web nsrelay admin logout <name>` ends all sessions of an account at once, also for accounts
from the identity provider. Logging out in the browser needs the form token of the session like every other
change.

**Shielding the host.** The engine does this itself whenever it applies a configuration and re-checks it every
minute: on every relay interface routing is off and an nftables table `nsrelay_engine` lets only ping, IGMP and
answers to the host's own connections in. Players therefore reach no service of the host through a relay address.
The web part adds a second line that needs no privileges: it closes connections that arrive on a relay address.
The interface with the default route is never touched. If something could not be set up (for example the engine
runs without `NET_ADMIN`), the relay keeps working and **System** shows what is missing; `nsrelay admin status`
prints `host prepared` or the open points.

`deploy/host/setup.sh` is optional and stricter, for a machine that only relays: Docker without forwarding and
iptables, and a table `nsrelay` that leaves only the loopback and the management interface open (further
interfaces: `NSRELAY_OPEN_IFACES="ens20 ens21"`). Both tables can exist side by side.

**First-run setup.** While no account can log in (no local account and no single sign-on configured), every page
leads to the setup and the first visitor creates the admin account. The web log says so at every start. The page
closes for good with the first account. To skip it, create the account before anybody can reach the UI:
`docker compose exec web nsrelay admin set-password <name>`.

## Your own logo

An admin can upload the logo of the LAN party on **System**, section "Logo der LAN" ("Logo of your LAN party").
It is shown in addition to the Netsession Relay mark, never instead of it: in the header, on the overview next to
the event name, on the sign-in page and, in the "98" look, on the desktop. Everybody sees it, also before signing
in.

- PNG or JPEG, at most 1 MiB and 2048 × 2048 pixels. No SVG, no GIF.
- The header is dark, so a version with a transparent background and light colours looks best.
- The relay does not keep your file. It decodes the picture, scales it down to at most 512 pixels on the longer
  side and stores a PNG it encoded itself, so metadata and anything else in the file are gone.
- "Logo entfernen" ("Remove logo") brings back the plain look. Both steps are in the audit log.
- The logo lives in the database, so it is part of every backup. The YAML export does not contain it.

## Backup and restore

The web part writes a backup every day into the volume `backups`: `nsrelay-<time>.db` (a consistent SQLite copy)
plus a readable YAML export; the last 14 are kept (`NSRELAY_BACKUP_KEEP` changes the number,
`NSRELAY_BACKUP_AUTO=0` switches the automatic backup off). The files are readable by their owner only (mode
0600): the database holds the password hashes and the secrets of the monitoring targets. **System** shows the
time of the last one and offers a download (a fresh copy, made at that moment). One more right now:
`docker compose exec web nsrelay backup`; a second one within the same second gets `-2` appended to its name. To keep
the backups in a directory of the host instead, set `NSRELAY_BACKUP_VOLUME=/path/on/host` (owner uid 10001).
Restore:

```sh
docker compose stop web
docker compose run --rm web backup restore /backups/nsrelay-<time>.db
docker compose start web
docker compose exec web nsrelay admin apply -note "after restore"
```

## Updating

`docker compose up -d` on its own does not update: the image `latest` is already on the machine, so Docker starts
the old version again. Fetch the new one first:

```sh
cd Netsession-Relay
docker compose exec web nsrelay backup   # a fresh backup, in case you want to go back
git pull                 # compose.yaml and the docs of the new version
docker compose pull      # the new image; "latest" always points to the newest release
docker compose up -d     # recreates both containers with it
```

If the image was built from the checkout (no access to the registry), the last two steps are
`docker compose up -d --build`.

- Configuration, accounts, logo and backups live in the volumes and stay. The database is migrated automatically
  when the web part starts; a migration never removes anything the previous version needs, so going back works too.
- The engine starts again with the configuration it ran before (`active.json`) and leaves the VLAN interfaces in
  place. While its container is recreated, no broadcasts are relayed – update between events, not during a match.
- What changed is in the [changelog](https://github.com/Netsession-LAN/Netsession-Relay/blob/main/CHANGELOG.md)
  and on the [releases page](https://github.com/Netsession-LAN/Netsession-Relay/releases).
- To stay on one version, set `NSRELAY_IMAGE=ghcr.io/netsession-lan/netsession-relay:v1.0.5` (in a `.env` file
  next to `compose.yaml`); to update, change the tag and run `docker compose up -d`. To go back, set the previous
  tag; if needed, restore the backup made before the update (see "Backup and restore").

## All settings

Every setting is an environment variable; none is required. `compose.yaml` passes the ones in the first table on
from the stack or a `.env` file. The second table is set by `compose.yaml` itself and only matters when you run
the binary without it (`deploy/systemd/`).

| Variable | Service | Without a value | Meaning |
|---|---|---|---|
| `NSRELAY_HTTP_ADDR` | web | `:8080` with `compose.yaml`; the binary on its own (`deploy/systemd/`) listens on `127.0.0.1:8080` | listen address of the web UI; `:8080` is every address of the host except the relay addresses, `192.0.2.10:8080` binds one address |
| `NSRELAY_LANG` | web | German | `en`: English until a user chooses a language |
| `NSRELAY_INSTANCE` | web | – | name of a second relay instance (e.g. `mDNS`); shown after signing in: in the header, the page title and the footer |
| `NSRELAY_TRUSTED_PROXIES` | web | none | reverse proxies whose forwarding headers count (see above) |
| `NSRELAY_PUBLIC_URL` | web | host of the OIDC redirect URL | the `https://` address users open (see above) |
| `NSRELAY_COOKIE_SECURE` | web | per request | `1` forces Secure cookies and HSTS, `0` switches them off |
| `NSRELAY_OIDC_ISSUER`, `NSRELAY_OIDC_CLIENT_ID`, `NSRELAY_OIDC_CLIENT_SECRET`, `NSRELAY_OIDC_REDIRECT_URL` | web | no single sign-on | OpenID Connect provider, all four or none (see above) |
| `NSRELAY_OIDC_NAME`, `NSRELAY_OIDC_GROUP_ADMIN`, `NSRELAY_OIDC_GROUP_OPERATOR`, `NSRELAY_OIDC_GROUP_VIEWER` | web | `SSO`, `relay-admin`, `relay-operator`, `relay-viewer` | name on the sign-in button and the groups that give the roles |
| `NSRELAY_BACKUP_AUTO` | web | on | `0`: no automatic backup |
| `NSRELAY_BACKUP_KEEP` | web | `14` | how many automatic backups are kept |
| `NSRELAY_BACKUP_VOLUME` | compose | volume `backups` | a directory of the host for the backups instead of the volume (owner uid 10001) |
| `NSRELAY_SNMP_ADDR` | web | the address of `NSRELAY_HTTP_ADDR` if it names one, else the address on the interface with the default route | address the SNMP agent binds; it never listens on every address |
| `NSRELAY_BEACON_KEY` | engine | a random key in the state volume | shared secret of relays that must recognise each other (see above) |
| `NSRELAY_ALLOWED_IFACES` | engine | all but the default-route interface | the only interfaces the engine may use; name all of them, the trunk too (see above) |
| `NSRELAY_IMAGE` | compose | `ghcr.io/netsession-lan/netsession-relay:latest` | another image or a fixed version |

| Variable | Service | Value in `compose.yaml` | Meaning |
|---|---|---|---|
| `NSRELAY_DB` | web | `/var/lib/nsrelay-web/nsrelay.db` | the SQLite database |
| `NSRELAY_SOCKET` | web, engine | `/run/nsrelay/engine.sock` | Unix socket between web part and engine |
| `NSRELAY_SOCKET_GID` | engine | `10001` | group that may use the socket (the web part's) |
| `NSRELAY_SNAPSHOT` | engine | `/var/lib/nsrelay/active.json` | the configuration the engine runs and starts with |
| `NSRELAY_BACKUP_DIR` | web | `/backups` | where backups are written; empty: no automatic backup |

`deploy/host/setup.sh` (optional) reads `NSRELAY_OPEN_IFACES`, see "Shielding the host".

## Removing the relay

The engine configures the network of the host, and it leaves that in place when it stops (a restart must not
interrupt anything). After `docker compose down` these are still there:

- one VLAN interface per network on the trunk (`<trunk>.<VLAN ID>`) with the relay address,
- the nftables table `inet nsrelay_engine`,
- policy routing rules with priority 7355 and the routing table 7355 (only if the relay had a management
  address to protect).

`nsrelay cleanup` removes all of it. It runs with the rights of the engine and refuses while an engine is still
running:

```sh
docker compose stop
docker compose run --rm engine cleanup    # prints what it removed
docker compose down                       # add -v to delete configuration, state and backups as well
```

It only deletes interfaces the engine created itself (they carry the alias `nsrelay`). The trunk, the management
interface and an interface you attached as a single device are not touched; on such a device the relay address
stays until you remove it (`ip addr del <relay address>/<prefix> dev <interface>`) or reboot, and so do the kernel
settings of the trunk (no routing, no IPv6 on it), which a reboot resets.

Without the image, the same by hand as root:

```sh
ip -o link show | grep 'alias nsrelay'            # the interfaces the engine created
for l in $(ip -o link show | grep 'alias nsrelay' | cut -d: -f2 | cut -d@ -f1); do ip link del "$l"; done
nft delete table inet nsrelay_engine
while ip rule del priority 7355 2>/dev/null; do :; done
ip route flush table 7355
```

If you ran the optional `deploy/host/setup.sh`, undo it separately. It wrote `/etc/sysctl.d/90-nsrelay.conf`,
`/etc/nftables.d-nsrelay.nft` (table `inet nsrelay`, with an include line in `/etc/nftables.conf`) and
`/etc/network/interfaces.d/nsrelay-trunk`, and it changed `/etc/docker/daemon.json` (the file from before is kept
next to it as `daemon.json.before-nsrelay`).
