# HTB and FlagYard

BinaryPilot includes direct REST integrations for HackTheBox and FlagYard. Platform URLs are resolved automatically; challenge names require an explicit platform.

## HackTheBox

Set an App Token from your HackTheBox profile:

```bash
export HTB_TOKEN="your-app-token"
```

Use the matching VPN profile for machine targets:

```bash
export HTB_VPN_OVPN=/absolute/path/to/machines_eu-release-1.ovpn
binarypilot --challenge https://app.hackthebox.com/machines/Lame
```

Challenge Docker instances do not need the VPN. Machines do. HTB provides separate VPN profiles for products such as machines, starting-point, sherlocks, fortresses, and seasonal; they are not interchangeable.

Examples:

```bash
binarypilot --challenge https://app.hackthebox.com/challenges/15
binarypilot --challenge "Lame" --platform htb
```

## FlagYard

Use either username/password or an access token:

```bash
export FLAGYARD_USERNAME="you"
export FLAGYARD_PASSWORD="your-password"
# or
export FLAGYARD_ACCESS_TOKEN="your-access-token"
```

Examples:

```bash
binarypilot --challenge https://ctf.flagyard.com/labs/12/challenges/34
binarypilot --challenge "Web 01" --platform flagyard
```

## Flag formats

- HTB challenges: `HTB{...}`.
- HTB machines: usually a bare 32-character hash for `user.txt` and `root.txt`; some products use `HTB{...}`.
- FlagYard: `FlagY{...}`.

Submission tools validate the format before calling the platform API.
