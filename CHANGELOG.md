# Evidencija izmjena

## 1.1.1 — 2026-12-07
- Ispravak skilla `pgh-power-bi` (dodan 2. 11. 2026., nakon verzije 1.0, bez zapisa u ovoj evidenciji): upućivao je
  na predložak u mapi `power-bi/karlovac/` „u ovom repozitoriju”, a te mape u repozitoriju nikad nije bilo. Sada
  upućuje na ogledni projekt na SharePointu (`1_Karlovac/4_Power_BI/`) i kaže da je to primjer strukture i načina
  rada, a ne gotov predložak.
- `pgh-power-bi`: novo pravilo — Power BI projekt grada ne ulazi u repozitorij, a predmemorija `cache.abf` (učitani
  podaci) i lokalne postavke ne kopiraju se ni dijele. Postupak za novi grad dopunjen: kopiranje bez predmemorije,
  putanja Mastera u parametru `MasterSheetPath`, uklanjanje vrijednosti upisanih izravno u upit, `UPUTE.txt` iznova.
  Dvije napomene vezane uz jedan grad poopćene.
- Skill upisan u `README.md`, `CLAUDE.md` i upute (`docs/UPUTE_ZA_KORISTENJE.md` i `.docx`, verzija 1.1.1);
  `reference/sharepoint-lokacije.md`: redak za Power BI projekt.
- `.gitignore`: `**/.pbi/` i `*.pbix`.
- Licencija: **EUPL-1.2**, nositelj prava REGEA — datoteka `LICENCE` (službeni engleski tekst) i odjeljak „Licencija”
  u `README.md`. Opcionalni skill `graphify` djelo je trećih osoba i ostaje pod vlastitom licencijom (Apache-2.0).
- `reference/sharepoint-lokacije.md`: site se navodi nazivom, bez web-adrese (repozitorij je javan); dodano kako do
  datoteka doći po nazivu.

## 1.1 — 2026-12-07
- Veza sa **scenarijskim dashboardom** Plana grijanja i hlađenja. Dashboard (motor u Master tablici, lokalna
  web-aplikacija, karta širenja CTS-a, objavljiva preslika, naredba `/pgh-dashboard`) održava se u zasebnom
  repozitoriju [`ivanprzulj-max/Plan_G-H_Dashboard`](https://github.com/ivanprzulj-max/Plan_G-H_Dashboard);
  u ovaj repozitorij njegov se kod **ne kopira**.
- Novi skill `pgh-scenarijski-dashboard`: upućuje na taj repozitorij, kaže kada se dashboard radi u lancu (nakon
  K2), koje ulaze treba od agenata i koja pravila vrijede (podaci grada izvan repozitorija, upis motora u Master
  samo uz odobrenje i zapis u `LOG_IZMJENA`).
- `README.md`, `CLAUDE.md` i upute (`docs/UPUTE_ZA_KORISTENJE.md` i `.docx`, verzija 1.1): novi odjeljak odnosno
  poglavlje *Scenarijski dashboard plana*.

## 1.0 — 2026-11-02
- Prva verzija repozitorija.
- Skillovi preuzeti iz osobne baze I. Pržulja (claude.ai): `hc-plan-creator`, `hc-scenario-analysis`,
  `pgh-protokol`, `revizija-dokumenata`, `formatiranje-studije`; opcionalno `project-graph`, `graphify`.
- `pgh-protokol`: dodan agent `pgh-prostorni` (mapa `radni/prostorni/`, prefiks `P-PRO-`, sudjelovanje u K2) —
  usklađeno s praksom na Karlovcu.
- Agenti `pgh-*` (7): **rekonstruirani** iz protokola i radnih artefakata agenata na SharePointu
  (`1_Karlovac/8_Radno/`, `7_Prostorna_analiza/`, `5_Plan_G&H/Radno/VERZIJA.md`), jer izvorne definicije nisu
  pronađene ni u bazi skillova ni na SharePointu. Treba ih pregledati i po potrebi zamijeniti izvornicima.
- Dodani `CLAUDE.md`, reference, predložak radnog direktorija, skripte i upute.
