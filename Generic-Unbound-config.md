Whereas with `/etc/hosts` we usually spoof the DNS to point to some non-existent server (e.g. `0.0.0.0` or `127.0.0.1`), with Unbound, we can convince the client that the malvertising host _doesn't exist in DNS at all_ (`NXDOMAIN`).

The key in Unbound is using its `local-zone: "$ad_domain" always_nxdomain` feature. Like BIND9's Request Policy Zones (RPZ), an "always_nxdomain" entry covers both IPv4 and IPv6, and always returns `NXDOMAIN` (does not exist).

A fully automated, quick and dirty blocklist generation script might look something like this (adapt to needs):

```bash
#!/bin/bash
SRC='/tmp/blocklist.orig'
UPSTREAM='https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts'
TMPFILE='/tmp/blocklist.tmp'
BLOCKLIST_FILE='/usr/local/etc/blocklist.conf'

if curl -Lo ${SRC} ${UPSTREAM} 2>/dev/null; then
  # if we can fetch an updated copy of the blocklist,
  # reformat it into Unbound syntax
  awk '$1 == "0.0.0.0" {print "local-zone: \""$2"\" always_nxdomain"}' ${SRC} > ${TMPFILE}
  if [[ -f ${BLOCKLIST_FILE} ]]; then
    # create a backup of an older, working blocklist, if such exists
    cp -p ${BLOCKLIST_FILE} ${BLOCKLIST_FILE}.bak
  fi
  cp ${TMPFILE} ${BLOCKLIST_FILE}
  chown root:root ${BLOCKLIST_FILE}
  chmod 0444 ${BLOCKLIST_FILE}
  if ! /usr/sbin/unbound-checkconf >/dev/null 2>&1; then
    # if the syntax if broken, revert / do not break DNS
    if [[ -f ${BLOCKLIST_FILE}.bak ]]; then
      mv ${BLOCKLIST_FILE}.bak ${BLOCKLIST_FILE}
    fi
    echo "check syntax" | mail -s "blocklist update failed" root
    exit 1
  fi
fi
```

Within `unbound.conf`, you'll want to reference the blocklist with an `include` statement, under the `server:` section, e.g:

```
# unbound.conf

server:
  interface: 127.0.0.1
  interface: ::1
<...>
  include: /usr/local/etc/blocklist.conf
<...>
```

You may need to restart Unbound for changes to take effect.

```bash
# Linux with systemd
systemctl restart unbound

# BSDs
/etc/rc.d/unbound restart
```