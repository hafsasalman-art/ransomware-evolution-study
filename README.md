# 🔐 Ransomware Evolution Study
### From CryptoLocker to LockBit: A Decade of Digital Extortion

> A cybersecurity research report tracing the technical and organizational evolution of ransomware from 1989 to the present day.

---

## 📋 Overview

This project is a comprehensive research report examining how ransomware has evolved over three decades — from a crude floppy-disk attack in 1989 to a multi-billion-dollar criminal industry operated by sophisticated, professional threat actors.

The report covers encryption techniques, attack vectors, monetization strategies, notable case studies, and modern defensive frameworks.

---

## 📁 Repository Structure

```
ransomware-evolution-study/
│
├── README.md                          ← You are here
├── Ransomware_Evolution_Study.docx    ← Full research report (Word format)
└── references/                        ← (Optional) source papers & links
```

---

## 📖 Report Contents

| Section | Topic |
|---|---|
| 1 | Introduction & Scope |
| 2 | Historical Background (1989–2012) — AIDS Trojan, GPCode, Scareware |
| 3 | The CryptoLocker Era (2013–2016) — Hybrid encryption, Bitcoin payments |
| 4 | Nation-State Ransomware — WannaCry, NotPetya, EternalBlue |
| 5 | Ransomware-as-a-Service (2018–2020) — GandCrab, REvil, DarkSide |
| 6 | Modern Era — Double extortion, LockBit, ALPHV/BlackCat |
| 7 | Encryption Techniques Timeline — XOR → ECC + Salsa20 |
| 8 | Attack Vector Analysis — Phishing, RDP, Supply Chain |
| 9 | Defense Strategies — Backups, EDR, Segmentation, IR Planning |
| 10 | Conclusion & Future Trends |
| 11 | References |

---

## 🦠 Key Ransomware Strains Covered

- **AIDS Trojan (1989)** — First ransomware; symmetric key embedded in binary
- **CryptoLocker (2013)** — Introduced RSA-2048 + AES-256 hybrid encryption; $27M+ extorted
- **CryptoWall (2014–16)** — Dominant strain; $325M+ in damages
- **WannaCry (2017)** — First ransomware worm; exploited EternalBlue (NSA exploit); 150 countries affected
- **NotPetya (2017)** — State-sponsored wiper disguised as ransomware; $10B+ in damages
- **REvil (2019–21)** — RaaS pioneer; demanded $70M in Kaseya attack
- **DarkSide (2020–21)** — Attacked Colonial Pipeline; caused US fuel crisis
- **LockBit (2019–present)** — Most prolific ransomware group globally; 40%+ market share (2023)
- **ALPHV/BlackCat** — First major ransomware written in Rust; cross-platform

---

## 🔑 Key Findings

1. **Encryption has matured**: From extractable hardcoded keys (1989) to multi-layer ECC + AES + Salsa20 hierarchies (2020s) — modern ransomware encryption is cryptographically unbreakable without attacker cooperation.

2. **Business model innovation drives growth**: The RaaS model lowered technical barriers to entry, dramatically expanding the criminal ecosystem by separating malware development from attack execution.

3. **Double extortion changed the game**: Data exfiltration before encryption means backups alone are no longer sufficient — victims now face regulatory, legal, and reputational exposure regardless of recovery capability.

4. **Nation-state involvement blurs lines**: WannaCry (North Korea) and NotPetya (Russia) demonstrate that ransomware techniques are now tools of geopolitical conflict.

5. **Defense requires layering**: No single control is sufficient. Effective defense combines offline backups, network segmentation, EDR, patch management, email security, and IR planning.

---

## 🛡️ Defense Framework Summary

```
Prevention   →  Patch management, email filtering, MFA
Detection    →  EDR / SIEM / network behavioral analytics
Containment  →  Network segmentation, isolation playbooks  
Recovery     →  3-2-1 offline backups, tested DR plans
Governance   →  IR planning, cyber insurance, security training
```

---

## 📚 References

Key sources used in this research include:

- FBI Internet Crime Reports (2019–2023)
- CISA #StopRansomware Guide (2023)
- Sophos State of Ransomware Report (2023)
- Greenberg, A. — *The Untold Story of NotPetya* (Wired, 2018)
- Liska & Gallo — *Ransomware: Defending Against Digital Extortion* (O'Reilly, 2016)
- Academic papers on WannaCry propagation, ransomware classification, and multi-stage crypto attacks

Full bibliography is included in the report document.

---

## 🎓 Academic Context

| Field | Detail |
|---|---|
| **Course** | Cybersecurity |
| **Semester** | 3rd Semester |
| **Report Type** | Research / Literature Study |
| **Submitted** | June 2026 |

---

## ⚠️ Disclaimer

This research is conducted strictly for **educational and academic purposes**. All ransomware strains discussed are analyzed in a defensive context. No malicious code is included in this repository. The goal of this research is to understand threats in order to build better defenses.

---

## 📬 Contact

Feel free to open an issue or reach out if you have questions, corrections, or suggestions for this research.

---

*Made with 🔒 and curiosity about how attackers think — so defenders can think better.*
