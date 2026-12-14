# Tailscale Access Policy: Least-Privilege Game Server Sharing

Tailnet policy for a homelab Palworld dedicated server that friends outside my tailnet can join. They can play on the server and do nothing else: no SSH, no admin console, and no access to anything else in the lab.

## Problem

Tailscale's default policy allows every connection between every device. Sharing the game server with friends under that default would give them every port on the machine, including SSH and RCON (the server's remote admin console).

## Solution

I replaced the default allow-all policy with explicit grants. Tailscale denies anything not explicitly granted, so these grants define everything that's allowed:

| Who | Destination | Allowed | Denied |
|---|---|---|---|
| Tailnet owner | All devices | All ports, Tailscale SSH (check mode) | n/a |
| Shared users (`autogroup:shared`) | `scrub-server` only | UDP 8211 (game), UDP 27015 (Steam query) | SSH (22), RCON (25575), all other ports and devices |

The game server isn't exposed to the public internet. Players reach it only through Tailscale.

## Design Decisions

- **Deny by default.** Removing the allow-all grant means anything not listed is blocked, so a new service on the server stays private until I add a grant for it.
- **`autogroup:shared` instead of listing each user.** Anyone who accepts a share invite gets game access right away, with no policy edit needed for each new friend. Removing access means revoking the share.
- **RCON blocked on purpose.** RCON can run admin commands such as kicking or banning players, saving, and shutting the server down, so only the owner gets it.
- **SSH in check mode.** Tailscale SSH asks the owner to sign in again from time to time, so a stolen or unlocked device doesn't give lasting shell access.
- **Hosts alias.** `scrub-server` maps to the server's Tailscale IP so the rules are easy to read and audit.

## Testing

The policy has a `tests` block that the Tailscale admin console runs every time the policy is saved. If a change breaks a test, the save is rejected, which keeps me from accidentally locking myself out of SSH.

To check it by hand from a shared user's device:

```bash
ssh user@<server-tailscale-ip>     # should time out (blocked)
```

Then join the server from Palworld at `<server-tailscale-ip>:8211`. The game should connect. (Port scanners can't reliably confirm UDP ports, so actually joining the game is the real test.)

## Lessons Learned

- The `src` field in `ssh` rules has to be a user, group, or autogroup. IP addresses and CIDRs are rejected (`IPs and CIDRs are not allowed`). Network rules in `grants` do accept IPs.
- Policy tests are a cheap safety net for any policy change and worth adding from the start.
- Anything posted publicly is sanitized first: no login emails, Tailscale IPs, tailnet names, or auth keys.

## Files

- `tailscale-policy.hujson`: the sanitized tailnet policy file (HuJSON: JSON that allows comments and trailing commas)
