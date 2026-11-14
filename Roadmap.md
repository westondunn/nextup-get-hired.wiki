This page is a summary. The ordered outcomes are in [docs/ROADMAP.md](https://github.com/westondunn/nextup-get-hired/blob/main/docs/ROADMAP.md), the readiness gates are in [docs/RELEASE_CHECKLIST.md](https://github.com/westondunn/nextup-get-hired/blob/main/docs/RELEASE_CHECKLIST.md), and live status is in the [tracking issue](https://github.com/westondunn/nextup-get-hired/issues/3).

| Phase | Aim | State on 2026-11-13 |
| --- | --- | --- |
| P0 | Tracking baseline and a local request boundary for the unauthenticated API | In progress; the request checks and the local session for sync settings are merged, the branching and contribution documents are open |
| P1 | Connect a Google account for read-only Gmail and Calendar, as the first connection path | Planned; issues filed |
| Not yet placed | Interoperability policy, a shared correspondence contract, evaluation of a second email adapter, an optional AI task contract, a compatibility matrix, and guided setup of the core | Planned; issues filed; priority provisional |
| P2 | Optional workflow access | Planned; not yet tracked |
| P3 | Optional AI assistance and operations tooling | Planned; first AI contract tracked |

## Known limitations

- The API has no authentication; ports are published on the loopback interface only.
- No external integration can be enabled in a supported way, and none has a support status.
- There is no guided setup.
- No platform is supported yet.

See the [security policy](https://github.com/westondunn/nextup-get-hired/blob/main/SECURITY.md) for the full list and for how to report a vulnerability privately.

---

Summary of the repository documents at commit [`71011e7`](https://github.com/westondunn/nextup-get-hired/commit/71011e788bf91cef013ef333828158ee3623d176). Last synchronized: 2026-11-13.
