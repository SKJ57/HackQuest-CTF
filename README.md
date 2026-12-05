# TCS HackQuest Season 11 — Writeups

Writeups for the challenges I solved in TCS HackQuest Season 11, by **Sujal Kumar Jaiswal** (CT ID: `CT20244510607`).

All solves were done on a Kali Linux VM (host: Windows 11).

## Results

| Challenge | Category | Points | Flag |
|---|---|---|---|
| [Spin Your Luck](challenges/spin-your-luck) | Client-side logic / web | 100 | `HQ11{e655c7247d9e847fc21a1bc5850e2120}` |
| [Blank Signature](challenges/blank-signature) | Web / authentication | 100 | `HQ11{8051e66c0f6f71cbfb2ff1079e2ff21e}` |
| [Identity Leak](challenges/identity-leak) | Digital forensics / certificate analysis | 100 | `HQ11{519f2daf7853e7412b6c6f31edf7a9d3}` |
| [Click Bait](challenges/click-bait) | Malware analysis / social engineering (ClickFix) | 100 | `HQ11{cf6429be1bb21e6248d16ba65c821456}` |

**Total: 400 points, 4/4 solved.**

## Structure

```
CTF/
└── challenges/
    ├── spin-your-luck/
    │   ├── README.md
    │   ├── exploit.js
    │   └── screenshots/
    ├── blank-signature/
    │   ├── README.md
    │   └── screenshots/
    ├── identity-leak/
    │   ├── README.md
    │   └── screenshots/
    └── click-bait/
        ├── README.md
        └── screenshots/
```

Each challenge folder has its own README with the challenge description, step-by-step approach, screenshots, flag, and root cause/fix. `spin-your-luck` also has an `exploit.js` with the console script used to solve it.

## Tools used across challenges

Browser DevTools (Network, Sources/Debugger, Console, Storage), CyberChef, jwt.io, OpenSSL, Python.

## Disclaimer

These writeups are for a sanctioned CTF (TCS HackQuest). The techniques shown (editing client-side state, forging unsigned/mis-verified JWTs, decoding certificate extensions, static malware analysis of a captured sample) were used only against challenge infrastructure provided by the organizers. The `click-bait` writeup documents a real-world technique (ClickFix); its PowerShell payload was analyzed statically and was never executed outside an isolated VM.
