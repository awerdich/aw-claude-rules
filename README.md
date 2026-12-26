# aw-claude-rules

Andreas Werdich's Claude plugin collection: a small Claude Code plugin marketplace.

## Plugins

### ccb-plugin

Claude plugin with skills for CCB.

| Skill | What it does |
|---|---|
| `globalprotect-setup` | Configures a freshly installed Palo Alto Networks GlobalProtect VPN client (CLI build) on Ubuntu Linux. |
| `hello` | Makes Claude greet you warmly and ask how it can help. A minimal example skill. |

Both skills only run when you invoke them yourself; Claude never triggers them on its own.

#### globalprotect-setup

A fresh GlobalProtect install on Ubuntu has three problems. The skill checks for each one and fixes only what is needed:

- **The user agent does not survive a reboot.** The CLI then reports `Cannot connect to local gpd service.` The skill adds a systemd drop-in so the login screen no longer takes the agent's place.
- **The built-in browser cannot complete Okta Verify 2FA.** The skill sets `<default-browser>yes</default-browser>` in `pangps.xml`, keeping a backup.
- **Internal host names do not resolve over the VPN.** The skill installs a NetworkManager dispatcher script that keeps the VPN's DNS servers applied in `systemd-resolved`.

It also installs a connect script, `hms-vpn`, in `~/.local/bin`. The default portal is `vpn.hms.harvard.edu`; set `GP_PORTAL` to use another one.

Most fixes need root. When Claude cannot use `sudo`, it gives you each command to run yourself and then verifies the result.

## Install

Install the `ccb-plugin` plugin from this marketplace (Claude Code 2.1.275 or later):

```
/plugin install ccb-plugin --marketplace awerdich/aw-claude-rules
```

## Usage

After installing the GlobalProtect `.deb` package on a new system, type:

```
/ccb-plugin:globalprotect-setup [internal-hostname]
```

The optional host name is used for the final DNS test once the VPN is connected.

For the greeting skill, type:

```
/ccb-plugin:hello
```

## License

See [LICENSE](LICENSE).
