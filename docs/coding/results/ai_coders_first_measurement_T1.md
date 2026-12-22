# Icons: AI kodiranje, prvo merenje (T1), 12. 12. 2026.

Dva AI kodera (ChatGPT/Codex gpt-6.2-sol i Qwen3.6:35b), zaključan protokol (kodbuk v0.2, uputstvo v0.2, sha256 u protocol/ZAKLJUCANO_sha256.txt), 55 jedinica (pilot 28 + validacija 27), stavke I1–I10. Nema ljudskih kodera; ovo nije dokaz pouzdanosti kodbuka.

## Slaganje (kapa isključuje "nejasno")
| Stavka | n | kapa | sirovo slaganje (od 55) |
|---|---|---|---|
| I1 | 54 | 1,00 | 54 |
| I2 | 54 | 0,66 (ispod 0,70) | 53 |
| I3 | 47 | 0,73 | 45 |
| I4 | 51 | 1,00 | 51 |
| I5 | 51 | 1,00 | 51 |
| I6 | 54 | 1,00 | 55 |
| I7 | 50 | 0,94 | 50 |
| I8 | 49 | 1,00 | 50 |
| I9 | 52 | 1,00 | 52 |
| I10 | 46 | 1,00 | 50 |

Ukupno sirovo slaganje 511 od 550 ocena (92,9 %).

## Napomene
- **I2 (kapa 0,66)**: samo dva neslaganja (country-flags: ChatGPT "ne", Qwen "da"; streamline-vectors: ChatGPT "nejasno", Qwen "da"). Kapa pada jer je raspodela jako nagnuta (ChatGPT 52 "da", Qwen 54 "da"); jedan par ne ulazi u kapu. Čitati uz sirovo slaganje (53/55); nije dokaz loše stavke.
- **"Nejasno"**: ChatGPT 42 od 550 (7,6 %), Qwen 7 od 550 (1,3 %). Parovi sa "nejasno" ne ulaze u kapu, pa se prijavljuju kao neslaganja i rešavaju u drugom krugu. Najviše: I3 (8 i 0), I10 (9 i 4), I8 (6 i 1), I7 (5 i 1).
- **I3**: 10 neslaganja, od toga 7 je ChatGPT "nejasno" naspram Qwen "ne" ili "da". Dva su stvarna suprotna (line-md i svg-spinners: ChatGPT "da", Qwen "ne").
- **Dokazi (doslovnost navoda)**: ChatGPT 0 nedoslovnih od 550; Qwen 11 od 550 (2,0 %): I3 četiri, I2 dva, ostale stavke po jedan. Jedna jedinica (custom-brand-icons) nosi 6 od 11.
- Protokol je zaključan pre T1; rezultati pilota v0.1 premešteni u results_pilot_v01.

## Sledeće
Fonts (pilot, validacija, zaključavanje, T1), zatim v33 render snimci. Ljudski koderi i recenzenti tek posle AI faze svih pet skupova.
