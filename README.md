# uscwoap helper

Check and mitigate CVE-2026-112445 (`com.apple.xpc.uscwoap`, a root shell any local user can start).
The real fix is macOS 27.2+. This helps Macs and VMs that can't update yet and run with SIP off.

```sh
curl -fsSL https://andrewschreiber.github.io/uscwoap/helper | sh                    # check (changes nothing)
curl -fsSL https://andrewschreiber.github.io/uscwoap/helper | sudo sh -s protect    # disable the daemon persistently
curl -fsSL https://andrewschreiber.github.io/uscwoap/helper | sudo sh -s unprotect  # undo (re-arms the bug)
```

Rather read it before running it as root:

```sh
curl --proto '=https' --proto-redir '=https' -fsSLO https://andrewschreiber.github.io/uscwoap/helper
shasum -a 256 helper      # compare with the SHA-256 below
less helper
sudo sh helper protect
```

SHA-256 of `helper` 3.1.2: `f2e2dc89ffc777d3a9b5be4eab663e3616371f928b6deec318b5cc582119c8c0`

| Exit | Meaning |
|---|---|
| 0 | not vulnerable, or protected durably |
| 1 | usage or runtime error |
| 2 | exposed, or protected for this boot only |
| 3 | refused: SIP is enabled, so only updating macOS helps |

`protect` runs `launchctl disable` and `launchctl bootout` for `com.apple.xpc.uscwoap`, then checks that
the override reached `/var/db/com.apple.xpc.launchd/disabled.plist`. Nothing is installed and nothing
runs in the background. With SIP on, launchd ignores the override, so the helper refuses: update macOS.

Published by Andrew Schreiber. An offering from [Sour](https://usesour.com).
