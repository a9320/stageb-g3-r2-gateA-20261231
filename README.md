# stageb-g3-r2-gateA-20261231 — G3 r2 Gate A (proxy precheck V0-V8) verification package

- Read first: `files/给GPT/00-说明与提问.md`
- Summary: `files/给GPT/01-gateA-summary.md`
- Final evidence (V0-V8, isolation applied): `files/给GPT/02-evidence/` (+ MANIFEST.sha256)
- Attempt1 (pre-isolation window, disclosed): `files/给GPT/03-attempt1-pre-isolation/`
- Authorized Gate A text: `files/给GPT/04-GateA-auth-authorized.md`

NOTE: disclosed incident - WSL distro rebooted between Gate 0 and Gate A (keepalive expired); ZCode missed the 2.2 startup isolation check at Gate A start; first pass V0-V6/V8 ran without isolation (V5 direct-bypass test returned HTTP 200 -> FAIL); isolation re-applied and full V0-V8 re-run clean.

Status: Gate A executed (V0-V8 PASS under isolation), pending GPT verification; Gate B NOT AUTHORIZED.
