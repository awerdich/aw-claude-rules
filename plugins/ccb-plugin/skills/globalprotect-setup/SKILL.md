---
name: globalprotect-setup
description: Configure a freshly installed Palo Alto Networks GlobalProtect VPN client (CLI build) on Ubuntu Linux so that it survives reboots, authenticates through the default browser (Okta Verify / SAML), and resolves internal host names over the VPN. Use after installing the GlobalProtect .deb package on a new system.
argument-hint: "[internal-hostname-to-test]"
disable-model-invocation: true
---

# GlobalProtect post-install setup (Ubuntu, CLI client)

Bring a fresh GlobalProtect installation to a working state. The default portal
is `vpn.hms.harvard.edu`; if the user names another portal, use that instead.
`$ARGUMENTS`, if given, is an internal host name to use for the final DNS test.
If it is empty, ask the user for one when you reach step 6.

A fresh install has three independent problems. Each step below checks for the
problem first and only changes something if the check shows it is needed.

| Problem | Symptom | Fix |
|---|---|---|
| User agent `PanGPA` is not running after a reboot | `Cannot connect to local gpd service.` | Step 2 |
| Built-in browser cannot complete Okta 2FA | Login window fails or stays blank | Step 3 |
| VPN DNS servers are not used | Internal names do not resolve, IPs work | Step 5 |

## Ground rules

- Almost every fix needs root. Try `sudo -n true` once. If it fails, do not
  retry with sudo: give the user each command to run themselves with the `!`
  prefix, wait for them to confirm, then verify the result yourself.
- Verify after every change by reading the state back. Do not assume a command
  the user ran succeeded.
- Back up any file under `/opt/paloaltonetworks/globalprotect/` before editing it.
- The bundled files are in `${CLAUDE_SKILL_DIR}/scripts/`. Use that absolute
  path in the commands you run or hand to the user.
- Connecting triggers the user's 2FA login. Never run `globalprotect connect`
  or `hms-vpn` yourself; ask the user to do it.

## Step 1 — Confirm the installation

```bash
dpkg -l | grep -i globalprotect
systemctl show gpd -p ActiveState -p SubState -p MainPID -p NeedDaemonReload
systemctl --user status gpa --no-pager | head -8
timeout 15 globalprotect show --version
```

Expected: package status `ii`, `gpd` active with a `PanGPS` main PID. If
`NeedDaemonReload=yes`, have the user run `sudo systemctl daemon-reload`.

Two processes matter and are easy to confuse:

- `PanGPS` — the root daemon, system unit `gpd.service`.
- `PanGPA` — the per-user agent, user unit `gpa.service`. The CLI talks to this
  one. When it is missing, the CLI reports `Cannot connect to local gpd
  service.` even though `PanGPS` is running fine.

## Step 2 — Keep the user agent alive across reboots

Cause: the installer enables `gpa.service` for every user in
`/etc/systemd/user/`, so the GDM login screen starts its own `PanGPA`. When the
real user logs in, their `PanGPA` finds that one connected and exits with
status 0. The unit has `Restart=on-failure`, so it is never retried, and the
greeter's agent dies a few seconds later with the greeter session.

How to recognise it:

- `systemctl --user status gpa` shows `inactive (dead)`, exit status 0, and a
  run time well under a second.
- `PanGPS.log` shows a `PanGPA pid …, uid …, gid …` line with a uid that is
  not the user's, shortly after boot.

Fix: a drop-in that skips the unit for the greeter's group. Do not assume that
group is `gdm`; read it from the log first, whatever the display manager:

```bash
grep -a 'PanGPA pid' /opt/paloaltonetworks/globalprotect/PanGPS.log | tail -8
getent group <gid>
```

Take the `gid` from the most recent line whose uid is not the user's (compare
with `id -u`) and resolve it to a group name with `getent group`. The uid on
that line may be a dynamic account that is not in `/etc/passwd` (recent GDM
releases run the greeter that way); only the gid matters here. Stop and tell
the user if that gid is one of the user's own groups (`id -G`), because the
drop-in would then disable their agent too. If the log has no such line, the
greeter is not starting an agent and this fix does not apply.

Write the drop-in with that group name in place of `<greeter-group>` (it is
`gdm` on Ubuntu with GDM):

```bash
sudo sh -c 'mkdir -p /etc/systemd/user/gpa.service.d && printf "[Unit]\nConditionGroup=!<greeter-group>\n" > /etc/systemd/user/gpa.service.d/no-greeter.conf'
```

For the current session, start the agent without a reboot (no sudo needed):

```bash
systemctl --user daemon-reload && systemctl --user start gpa
```

Verify: `systemctl --user status gpa` is `active (running)` and lists the
drop-in, and `globalprotect show --status` answers. The drop-in is only proven
after a reboot; tell the user that and re-check when they have rebooted: `gpa`
is `active (running)` without a manual start, and `PanGPS.log` has no new
`PanGPA pid` line with a uid other than the user's since the boot time
(`uptime -s`).

## Step 3 — Use the default browser for SAML / Okta login

Read `/opt/paloaltonetworks/globalprotect/pangps.xml` and check for a
`<default-browser>` tag inside `<Settings>`. There are four cases; in each one
that edits the file, leave every other setting untouched. The commands write a
timestamped backup and print its name, so an earlier backup is never
overwritten.

1. The tag is present with the value `yes`: skip this step.

2. The tag is present with any other value (for example `no`): change that
   value in place. Do not add a second tag.

   ```bash
   sudo sh -c 'f=/opt/paloaltonetworks/globalprotect/pangps.xml; b=$f.bak.$(date +%Y%m%d-%H%M%S); cp -p $f $b && echo "backup: $b" && sed -i "s|<default-browser>[^<]*</default-browser>|<default-browser>yes</default-browser>|" $f'
   ```

3. `<Settings>` exists but has no `<default-browser>` tag: add only that one
   tag.

   ```bash
   sudo sh -c 'f=/opt/paloaltonetworks/globalprotect/pangps.xml; b=$f.bak.$(date +%Y%m%d-%H%M%S); cp -p $f $b && echo "backup: $b" && sed -i "s|^\(\s*\)<Settings>\s*$|&\n\1\t<default-browser>yes</default-browser>|" $f'
   ```

4. There is no `<Settings>` section: back the file up the same way, then
   create `<Settings>` as the first child of `<GlobalProtect>` containing just
   that tag.

Then restart the daemon so it reads the file, and restart the agent:

```bash
sudo systemctl daemon-reload && sudo systemctl restart gpd
systemctl --user restart gpa
```

Verify:

- `diff <backup> /opt/paloaltonetworks/globalprotect/pangps.xml`, with the
  backup name the command printed, shows exactly one added line (case 3) or
  one changed line (case 2).
- `grep -c '<default-browser>' /opt/paloaltonetworks/globalprotect/pangps.xml`
  prints `1`.
- The file is still well-formed:
  `python3 -c "import xml.dom.minidom; xml.dom.minidom.parse('/opt/paloaltonetworks/globalprotect/pangps.xml')"`
- `grep default-browser ~/.GlobalProtect/PanGPA.log | tail -3` shows
  `default-browser value is 1` (it is 0 before the change).

## Step 4 — Install the connect script

Copy `${CLAUDE_SKILL_DIR}/scripts/hms-vpn` to `~/.local/bin/hms-vpn` and make it executable. Check
that `~/.local/bin` is on `PATH`. The script starts the user agent if needed
and runs `globalprotect connect --portal <portal>`; the portal can be
overridden with the `GP_PORTAL` environment variable. If the user's portal is
not the default, change the default in their copy.

Ask the user to run `hms-vpn` and complete the browser login, then confirm
with `globalprotect show --status` and `globalprotect show --details`.

## Step 5 — Make the VPN DNS servers stick

Check this only while the VPN is connected.

```bash
resolvectl status gpd0 --no-pager
grep -E 'resolvectl (dns|domain) gpd0' /opt/paloaltonetworks/globalprotect/PanGPS.log | tail -2
nmcli -g ipv4.dns,ipv4.dns-search connection show gpd0
```

Cause: at connect time GlobalProtect runs `resolvectl dns gpd0 …` and
`resolvectl domain gpd0 ~. <suffix>`, but the setting is lost again right
away (NetworkManager manages `gpd0` and pushes its own DNS state to
`systemd-resolved`). The link ends up with no DNS servers, so all lookups go to
the local network's resolver. The servers themselves work: querying one of them
directly with `dig @<server> <name>` returns the right answer.

The problem is present when `resolvectl status gpd0` shows `Current Scopes:
none` while the log shows that GlobalProtect did set servers.

Fix: install the bundled NetworkManager dispatcher script. It re-applies the
servers and domains that GlobalProtect stored in the `gpd0` NetworkManager
profile whenever an interface comes up or DNS changes, and always includes the
`~.` routing domain. No server or suffix is hard-coded, and it does nothing
when `gpd0` is absent or when both servers and domains are already correct.

```bash
sudo install -m 755 -o root -g root "${CLAUDE_SKILL_DIR}/scripts/90-globalprotect-dns" /etc/NetworkManager/dispatcher.d/90-globalprotect-dns
```

To repair the connection that is already up, take the server and domain values
from the `nmcli` output above and apply them once:

```bash
sudo resolvectl dns gpd0 <server1> <server2> && sudo resolvectl domain gpd0 '~.' <suffix>
```

The `~.` routing domain sends every lookup to the VPN's DNS servers while
connected, which matches a full-tunnel VPN. Short host names are completed only
with the search suffixes the portal hands out.

If the setting is wiped again even with the dispatcher script in place, the
fallback is to make NetworkManager leave the interface alone: create
`/etc/NetworkManager/conf.d/gpd0-unmanaged.conf` containing
`[keyfile]` and `unmanaged-devices=interface-name:gpd0`, then reload
NetworkManager. This fallback is untested; say so if you use it.

## Step 6 — Final check

Have the user run `globalprotect disconnect` and then `hms-vpn`, so the
dispatcher script is exercised by a real connect. Then:

```bash
resolvectl dns gpd0; resolvectl domain gpd0
getent hosts <internal-hostname>
getent hosts www.google.com
```

All three must succeed. Check once more a few minutes later to confirm the DNS
setting holds.

Finish with a short report: which of the three problems were present, what was
changed (files created, the backup of `pangps.xml`), and anything that is still
unverified, such as the drop-in from step 2 before a reboot.

## Where to look when something else is wrong

| File | Content |
|---|---|
| `/opt/paloaltonetworks/globalprotect/PanGPS.log` | Daemon log: agent connections, DNS and route setup |
| `~/.GlobalProtect/PanGPA.log` | User agent log: configuration values, portal requests |
| `~/.GlobalProtect/PanGPI.log` | CLI log: `ConnectToGPA fail` means the agent is not running |
| `/opt/paloaltonetworks/globalprotect/pan_gp_event.log` | Short event history |
| `/opt/paloaltonetworks/globalprotect/install.log` | What the package installer did |

The system journal is only readable by members of group `adm`; without it,
these log files are the main evidence.
