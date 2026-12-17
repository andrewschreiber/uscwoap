# uscwoap helper

Check and mitigate CVE-2026-112445 (`com.apple.xpc.uscwoap`, a root shell any local user can start).
The real fix is macOS 27.2+. This helps Macs and VMs that can't update yet and run with SIP off.

```sh
curl -sL andrewschreiber.github.io/uscwoap/helper | sh                    # check (changes nothing)
curl -sL andrewschreiber.github.io/uscwoap/helper | sudo sh -s protect    # disable the daemon persistently
curl -sL andrewschreiber.github.io/uscwoap/helper | sudo sh -s unprotect  # undo (re-arms the bug)
```

With SIP on, launchd ignores the override and the helper refuses: update macOS.
Read [`helper`](helper) before running it with sudo. An offering from [Sour](https://usesour.com).
