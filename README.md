# PGH toolkit — Planovi grijanja i hlađenja (Claude skillovi i agenti)

Skillovi i agenti za **izradu, reviziju i analitiku Planova grijanja i hlađenja (PGH)** prema čl. 25. i
Prilogu X. Direktive (EU) 2023/1791, metodologiji projekta ESCALATE i REGEA predlošku.
Nastalo na Planu G&H Grada Karlovca.

📘 **Upute za korištenje (samostalan dokument):** [`docs/UPUTE_ZA_KORISTENJE.docx`](docs/UPUTE_ZA_KORISTENJE.docx)
· [Markdown verzija](docs/UPUTE_ZA_KORISTENJE.md)

## Brzi početak (Claude Code)
```bash
git clone https://github.com/ivanprzulj-max/Planovi-claude-toolkit.git
cd Planovi-claude-toolkit
claude
```
U Claude Codeu: `/agents` → mora prikazati sedam `pgh-*` agenata. Detalji i alternative (Claude Desktop,
claude.ai) su u uputama.

## Scenarijski dashboard (zaseban repozitorij)
Interaktivni dashboard plana — klizači → preračun u Master tablici grada → grafovi, ulaganja i karta širenja
CTS-a; lokalna web-aplikacija i objavljiva preslika — **nije u ovom repozitoriju**. Kod, upute i naredba
`/pgh-dashboard` održavaju se na jednom mjestu:
**[ivanprzulj-max/Plan_G-H_Dashboard](https://github.com/ivanprzulj-max/Plan_G-H_Dashboard)**
```powershell
git clone https://github.com/ivanprzulj-max/Plan_G-H_Dashboard.git C:\repos\Plan_G-H_Dashboard
```
Zatim dvoklik na `Postavi.cmd` i, u Claude Codeu otvorenom u toj mapi, `/pgh-dashboard <grad>`. Kada ga u lancu
raditi (nakon K2) i koja pravila vrijede: skill `pgh-scenarijski-dashboard` i poglavlje *Scenarijski dashboard
plana* u uputama.

## Sadržaj
| Mapa | Što |
|---|---|
| `CLAUDE.md` | upute glavnoj sesiji: lanac agenata, kapije K1–K3, nepovrediva pravila |
| `.claude/skills/` | `hc-plan-creator`, `hc-scenario-analysis`, `pgh-protokol`, `revizija-dokumenata`, `formatiranje-studije`, `pgh-scenarijski-dashboard` (veza s repozitorijem dashboarda), `pgh-power-bi` (Power BI izvještaj iz Master tablice; ogledni projekt je na SharePointu) |
| `.claude/agents/` | `pgh-podaci`, `pgh-tehnicki`, `pgh-financijski`, `pgh-pravnik`, `pgh-prostorni` (GIS), `pgh-pisac`, `pgh-kontrolor` |
| `skills-opcionalno/` | `project-graph`, `graphify` (graf znanja nad mapom projekta) |
| `reference/` | SharePoint lokacije kanonskih podloga; lekcije iz izrade Plana Karlovac |
| `predlosci/gradovi/_PREDLOZAK/` | radni direktorij novog grada |
| `skripte/` | instalacija (Windows/macOS/Linux), pakiranje skillova u .zip, izrada uputa u .docx |
| `docs/` | upute za korištenje |
| `LICENCE` | licencija EUPL-1.2 (službeni engleski tekst) |

## Kanonske podloge (SharePoint, site EUProjekti)
`LIFE 2021-2027/LIFE 2023-CET-LOCAL-ESCALATE/2_Planovi/1_Karlovac/`
- `5_Plan_G&H/Plan_G&H_Karlovac_finalno_v3.0.docx` — proširena verzija (logika i struktura plana)
- `6_Plan_G&H_komprimirano/Plan_G&H_Karlovac_sazeto.docx` — sažeta verzija (podloga za grad)
- `5_Plan_G&H/MasterSheet_Karlovac.xlsx` — Master tablica (svaki plan mora imati svoju)

Podaci gradova, planovi, Master tablice i Power BI projekti gradova **ne idu u ovaj repozitorij** — kanon je na SharePointu.

## Tri pravila koja se ne krše
1. Master tablica je jedini izvor brojčane istine — ispravak ide **prvo u Master, pa u plan**.
2. Master mijenja samo `pgh-podaci`, samo uz izričito odobrenje, nikad spremanjem kroz `openpyxl`.
3. Gradovi su strogo odvojeni; Karlovac je predložak logike, ne izvor brojki.

## Licencija

```
Copyright © 2026 REGEA — Regionalna energetsko-klimatska agencija Sjeverozapadne Hrvatske
Licensed under the EUPL
```

Skillovi, agenti, predlošci, skripte i dokumentacija u ovom repozitoriju dostupni su pod **Javnom licencijom
Europske unije, v. 1.2 (European Union Public Licence, EUPL-1.2)**. Puni tekst na engleskom je u datoteci
[`LICENCE`](LICENCE); tekst iste vrijednosti na hrvatskom i ostalim službenim jezicima Europske unije objavljen je u
prilogu Provedbene odluke Komisije (EU) 2017/863: <https://eur-lex.europa.eu/legal-content/HR/TXT/?uri=CELEX:32017D0863>.

Ukratko: paket smijete koristiti, mijenjati i dijeliti. Tko dijeli izvornu ili izmijenjenu inačicu, dijeli je pod
istom licencijom (ili licencijom koju EUPL navodi kao kompatibilnu), uz izvorni kod, i zadržava obavijesti o
autorskom pravu i licenciji. Paket se daje „kakav jest”, bez jamstava. Mjerodavan je tekst licencije, ne ovaj sažetak.

Licencija se odnosi na sadržaj ovog repozitorija. Podaci gradova, planovi, Master tablice i Power BI projekti gradova
nisu u repozitoriju.

Opcionalni skill u mapi `skills-opcionalno/graphify/` djelo je trećih osoba pod licencijom Apache-2.0 (vidi `LICENSE`
i `NOTICE` u toj mapi).
