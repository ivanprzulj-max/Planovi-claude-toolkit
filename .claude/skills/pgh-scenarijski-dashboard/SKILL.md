---
name: pgh-scenarijski-dashboard
description: Scenarijski dashboard Plana grijanja i hlađenja — interaktivni alat za sastanke s gradom i dionicima (klizači obnove, širenja CTS-a i mjera → preračun u Master tablici grada → grafovi, ulaganja i karta širenja toplinske mreže; lokalna web-aplikacija i objavljiva preslika). Koristi kad korisnik traži "dashboard", "scenarijski dashboard", "interaktivni prikaz scenarija", "kalkulator scenarija", "alat za sastanak s gradom", "karta širenja CTS-a u pregledniku", "preslika plana", "artefakt plana" ili "dashboard za [grad]". Dashboard se ne piše iznova i nije u ovom repozitoriju — kod, upute i naredba /pgh-dashboard su u zasebnom repozitoriju ivanprzulj-max/Plan_G-H_Dashboard; ovaj skill kaže kako ga preuzeti, kada ga u lancu raditi i koja pravila vrijede. Za Power BI izvještaj koristi pgh-power-bi.
---

# Scenarijski dashboard PGH-a — veza s repozitorijem dashboarda

**Kod dashboarda nije u ovom repozitoriju.** Neutralni predložak, isti za sve gradove, održava se na jednom mjestu:

**<https://github.com/ivanprzulj-max/Plan_G-H_Dashboard>** (licencija EUPL-1.2)

Ondje su računski motor (`skripte/build_engine.py`, `skripte/test_engine.py`), lokalna aplikacija (`app/`), gradnja
objavljive preslike (`prototip/build_artifact.py`), lanac karte (`skripte/karta_osnovna.py`, `skripte/karta_pp/`),
obrasci za grad (`predlozak/`), izmišljeni demo-grad (`demo/`), pravila rada (`CLAUDE.md`), postupak korak po korak
(`UPUTA.md`) i projektni skill s naredbom `/pgh-dashboard <grad>`.

Ne kopiraj kod dashboarda u ovaj repozitorij i ne piši dashboard iznova: tako nastaju dvije inačice istih pravila
izračuna, a samo jedna je provjerena.

## Što dashboard jest, a što nije

- Tri dijela: (1) **motor u Master tablici grada** — listovi `DB_*` s formulama koje samo čitaju postojeće listove;
  (2) **lokalna web-aplikacija** koja u pozadini upravlja Excelom; (3) **objavljiva preslika** (npr. Claude artefakt)
  s JS preslikom motora, dokazano jednakom Excelu.
- Motor je godišnja bilanca s izborom izvora po LCOH-u: alat za usporedbu scenarija i razgovor s dionicima, **ne
  zamjena za proračune u Planu** ni za satni model sustava. Usporedba s ciljnim scenarijem Plana stalno je vidljiva
  u sučelju.
- Nije Power BI izvještaj — za to služi skill `pgh-power-bi`.

## Kada u lancu

Nakon kapije **K2**: dashboard čita ono što je u Masteru odlučeno — mjere, potencijale, troškove i ciljni scenarij.
Prije toga nema što prikazati.

| Ulaz za dashboard | Odakle dolazi |
|---|---|
| Master tablica grada s mjerama, troškovima i ciljnim scenarijem | `pgh-podaci`, `pgh-tehnicki`, `pgh-financijski`; odluka na K2 |
| GIS slojevi: toplinska mreža, lokacije i trase mjera, zone širenja | `pgh-prostorni` (izlaz prostorne analize Plana) |
| PDF-ovi prostornih planova sa sačuvanim slojevima; razine ograničenja | `pgh-prostorni`, `pgh-pravnik` |
| Odluke: koje se mjere prikazuju, njihove uloge, pretpostavke dashboarda | korisnik (voditelj plana) |

Ako nekog ulaza nema, reci što nedostaje. Ne crtaj okvirne zone ni trase i ne posuđuj brojke, stope ni mjere
drugoga grada.

## Kako ga postaviti (jednom po računalu)

Treba: Windows, Microsoft Excel (desktop), Python 3.12 ili noviji, Git i Claude Code.

1. Kloniraj repozitorij **izvan OneDrivea**:

   ```powershell
   git clone https://github.com/ivanprzulj-max/Plan_G-H_Dashboard.git C:\repos\Plan_G-H_Dashboard
   ```

2. Pokreni `Postavi.cmd` (dvoklik). Stvara Python okruženje, instalira pakete i na izmišljenom gradu prolazi cijeli
   postupak; mora završiti sa šest kvačica i porukom „Sve radi”.
3. Otvori mapu `C:\repos\Plan_G-H_Dashboard` u Claude Codeu i napiši `/pgh-dashboard <grad>`. Dalje vodi skill toga
   repozitorija: odluke, definicija grada, gradnja motora na kopiji Mastera, karta i objava preslike.

Rad na dashboardu vodi se u Claude Codeu otvorenom **u mapi repozitorija dashboarda**, ne u ovoj: ondje vrijede
njegov `CLAUDE.md` i `UPUTA.md`. Ako korisnik zatraži dashboard dok si u ovom repozitoriju, objasni ove korake i
provjeri preduvjete; kloniranje i `Postavi.cmd` (preuzima Python pakete) pokreći samo uz korisnikov pristanak.

## Pravila koja vrijede i za dashboard

- **Podaci grada ne ulaze ni u jedan repozitorij.** Definicija grada, parametri, karta i preslika žive u mapi
  podataka grada na SharePointu (npr. `<grad>/8_Radno/Dashboard_podaci`), a Master ostaje gdje jest.
- **Upis motora u kanonski Master je izmjena Mastera:** numerirani popis izmjena → izričito odobrenje korisnika →
  sigurnosna kopija → upis → zapis u `LOG_IZMJENA`. Motor dodaje samo listove i imenovane raspone `DB_*`; postojeće
  listove ne mijenja. Gradnja i sve provjere rade se na **kopiji Mastera izvan OneDrivea**; upis izvodi skripta
  dashboarda (`build_engine.py --log`), nikad `openpyxl`.
- **Nakon svake revizije Mastera** motor se gradi ponovno — umetnuti redak pomiče reference koje motor čita — a
  preslika se objavljuje iznova.
- **Objava preslike** tek kad korisnik potvrdi da stranica ne nosi ništa povjerljivo: tko ima poveznicu, vidi sve.
- Lozinke i ključevi (npr. za GIS poslužitelj) ne ulaze u kod, datoteke ni razgovor; prijavu pokreće samo korisnik.
- Brojke se ne izmišljaju: svaki parametar motora je formula na ćeliju Mastera ili pretpostavka označena `[P]`, s
  izvorom i odlukom korisnika.

## Ažuriranje

Dashboard se ažurira u svojoj mapi (`git pull`); ako se promijenila verzija motora, ponavljaju se gradnja i provjere
(`UPUTA.md` toga repozitorija, dio F). Poboljšanja jezgre — pravila izračuna, sučelje — predlažu se ondje, ne ovdje.
