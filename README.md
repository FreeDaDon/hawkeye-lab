# HawkEye Lab — Network Forensics Investigation

This repository contains a complete, step‑by‑step write‑up of a HawkEye (Reborn v9) network forensics investigation performed in Wireshark, including timeline building, IOC extraction, exfiltration analysis, and host attribution.

## Scenario (TL;DR)
An accountant received a phishing email with a link that delivered malware. The resulting traffic showed staged exfiltration over SMTP every 10 minutes. This repo documents how each finding was derived from the PCAP and the artifacts produced during analysis.

## Files
- `HawkEyeLab_writeup.md` — the full investigation write‑up (Q1–Q24) with screenshots referenced.
- `images/` — screenshots used by the write‑up (e.g., `HEq1.png` … `HEq24.png`).
- `.gitignore` — ignores common local/IDE/system clutter.
- `LICENSE` — project license (MIT).


## Quick Start
1. Clone or download this repo.
2. Open `HawkEyeLab_writeup.md` and follow along with the screenshots in `images/`.
3. (Optional) Use the recommendations/IOCs at the end of the write‑up to build detections or lab exercises.

## Key Findings (from the write‑up)
- Initial vector: phishing → `proforma-invoices.com`.
- Malware: **HawkEye Reborn v9** delivered as `tkraw_Protected99.exe`.
- Host OS: Windows 7 (UA: `Windows NT 6.1`).
- Exfil: SMTP (Exim 4.91) every ~10 minutes to `sales.del@macwinlogistics.in`.
- Notable IOCs: domain `proforma-invoices.com` → `217.182.138.150` (FR); exfil IP `23.229.162.69` (US); sample MD5 `71826ba081e303866ce2a2534491a2f7`.

## Repository Layout
```
/
├─ README.md
├─ HawkEyeLab_writeup.md
├─ images/              # HEq1.png ... HEq24.png
├─ .gitignore
└─ LICENSE
```

## Tools & Techniques
- Wireshark (Conversations, Endpoints, Export Objects, Follow Streams)
- MAC OUI & IP Geo lookup
- Base64 decoding (SMTP AUTH)
- Hashing (MD5) for IOC sharing

## License
MIT — see `LICENSE` for details.

## Acknowledgments
Based on a HawkEye lab challenge format; this write‑up was produced for educational purposes.
