---
name: pgh-power-bi
description: Izrada i održavanje Power BI izvještaja (projekt .pbip — semantički model u TMDL-u + izvješće u JSON-u) za Plan grijanja i hlađenja, s podacima koji se Power Queryjem vuku izravno iz Master tablice grada. Koristi kad korisnik traži "Power BI", "PBI", "dashboard u Power BI-ju", "izvještaj iz Master tablice", "vizualizacija plana", "prilagodi Power BI za [grad]", ili kad se Power BI izvještaj ne otvara / javlja grešku. Ogledni projekt (Plan G&H Karlovac) nije u ovom repozitoriju, nego na SharePointu, u mapi grada 4_Power_BI.
---

# Power BI izvještaj Plana G&H (format .pbip)

**Ogledni projekt nije u ovom repozitoriju.** Repozitorij je javan, a Power BI projekt grada nosi
podatke toga grada. Ogledni projekt (Plan G&H Karlovac) nalazi se na SharePointu, u mapi
`2_Planovi/1_Karlovac/4_Power_BI/` (popis lokacija: `reference/sharepoint-lokacije.md`); otvara se
preko Microsoft 365 konektora ili u lokalno sinkroniziranoj mapi. Izrađen je 11. 8. 2026. nad
tadašnjom Master tablicom (`MasterSheet_Karlovac.xlsx`); upute izvornika su u datoteci `UPUTE.txt`
u toj mapi — pročitaj ih prije rada.

- To je **primjer strukture i načina rada, a ne gotov predložak**: njegovi upiti čitaju točno
  određene retke Master tablice toga grada, u stanju iz kolovoza 2026. Za novi grad svaki se upit
  provjerava i po potrebi piše iznova.
- Ako mapi nemaš pristup, **reci to i stani** — ne rekonstruiraj projekt napamet.

## Zašto .pbip, a ne .pbix
`.pbip` je tekstualni format (TMDL za model, JSON za izvješće): može se pregledavati, mijenjati i
verzionirati u Gitu, a Claude ga može generirati i ispravljati. `.pbix` je binaran — iz Power BI
Desktopa se po želji sprema *File → Save As → .pbix* za distribuciju.

## Struktura projekta
```
Plan_GH_<Grad>.pbip                      # ulazna datoteka — otvara se u Power BI Desktopu
Plan_GH_<Grad>.SemanticModel/
  definition/
    model.tmdl, database.tmdl
    expressions.tmdl                     # parametar MasterSheetPath (putanja do Mastera)
    tables/<Tablica>.tmdl                # po jedna tablica: stupci + Power Query (M) particija
  .pbi/                                  # LOKALNA predmemorija — ne ide u Git
Plan_GH_<Grad>.Report/
  definition/report.json, version.json, pages/...   # stranice i vizuali
Test_minimalni.pbip / .Report            # dijagnostika: isti model, jedan vizual
```

## Pravila (iz izrade za Karlovac)
1. **Master je jedini izvor podataka.** Upiti čitaju Master izravno (Power Query → Excel);
   nikakve brojke se ne upisuju ručno u model. Iznimka mora biti zapisana u `UPUTE.txt`
   (tipičan slučaj: vrijednost u Masteru postoji samo kao tekstna bilješka pa je u upit unesena
   kao fiksna — to je dug koji treba zatvoriti, ne obrazac).
2. **Putanja je parametar** `MasterSheetPath` (u `expressions.tmdl`). Svaki korisnik ga mijenja u
   *Transform data → Manage parameters* na svoju OneDrive putanju. Nikad ne ugrađuj osobnu putanju
   u upite.
3. **Pozicijska ovisnost.** Ako upit čita točno određene retke lista, umetanje/brisanje redaka u
   Masteru ruši upit. Kad je moguće, čitaj **imenovane raspone** ili tablice Excela, ili
   pronalazi retke po oznaci u stupcu A, a ne po broju retka. Popis listova o kojima izvješće
   ovisi zapiši u `UPUTE.txt`.
4. **Definicija izvješća mora imati blok `themeCollection`.** Bez njega Power BI Desktop pri
   otvaranju javlja *Došlo je do pogreške prilikom prikaza izvješća* (`Cannot read properties of
   undefined (reading 'customTheme')`). Model pri tome može biti ispravan.
5. **Dijagnostika:** uz glavno izvješće isporuči `Test_minimalni` (isti model, jedna stranica,
   jedan vizual tablice). Otvara se test, a glavno ne → greška je u vizualu; ne otvara se ni test
   → greška je u formatu izvješća ili modelu.
6. **Verifikacija prije isporuke:** svaku KPI karticu i ključnu vrijednost usporedi s Masterom
   i broj provjera (provedeno / uspješno) zapiši u `UPUTE.txt`.
7. Ne zbrajaj nizove koji su replicirani radi grafikona (npr. hlađenje kopirano po scenarijima) —
   to se izrijekom napiše u `UPUTE.txt`.
8. Raspakiravanje/kopiranje uvijek u **novu, praznu mapu** (stari `.pbi/` cache zbunjuje Desktop).
9. Oznake mjera, scenarija i nazivi u izvješću moraju pratiti **aktualnu** verziju Plana i
   Mastera (npr. preimenovanje scenarija ili mjera povlači izmjenu izvješća).
10. **Power BI projekt grada ne ulazi u ovaj repozitorij** (javan je): ni semantički model, ni
    izvješće, ni `UPUTE.txt` s brojkama grada. Živi u mapi grada na SharePointu
    (`<n>_<Grad>/4_Power_BI/`). U mapi `.pbi/` datoteka `cache.abf` je lokalna predmemorija modela
    **s učitanim podacima**, a `localSettings.json` postavke koje vrijede samo za jednog korisnika
    i računalo: ne kopiraju se, ne dijele i ne verzioniraju (Desktop otvara projekt i bez
    predmemorije).

## Postupak za novi grad
1. Kopiraj ogledni projekt sa SharePointa u novu, praznu mapu **izvan Gita** — npr.
   `gradovi/<grad>/power-bi/` u radnom direktoriju grada (mapa `gradovi/` ne šalje se na GitHub) —
   **bez predmemorije i lokalnih postavki** (`.pbi/cache.abf`, `.pbi/localSettings.json`;
   pravilo 10). Preimenuj `Plan_GH_Karlovac.*` u `Plan_GH_<Grad>.*` i ispravi reference u `.pbip`,
   u `definition.pbir` (glavno izvješće i `Test_minimalni`) te naziv (`displayName`) u datotekama
   `.platform`.
2. Usporedi strukturu Mastera novog grada s Karlovčevim (nazivi listova, raspored redaka) — za svaki
   upis u `tables/*.tmdl` provjeri da list i raspon postoje. Razlike riješi u M-upitima.
3. Postavi zadanu vrijednost `MasterSheetPath` na Master novog grada (ogledni projekt nosi putanju
   računala na kojem je izrađen).
4. Prilagodi tekstove stranica i nazive u modelu (naziv grada, scenariji, mjere). **Ne prenosi
   brojke Karlovca** — KPI kartice moraju čitati Master novog grada. Vrijednosti koje su u oglednom
   projektu upisane izravno u upit (popisane su u njegovu `UPUTE.txt`) ukloni ili zamijeni čitanjem
   iz Mastera novog grada.
5. Otvori u Power BI Desktopu (verzija 2024.+), *Refresh*, provjeri svaku stranicu.
6. Napravi kontrolne provjere prema Masteru (pravilo 6) i napiši `UPUTE.txt` novog grada — iznova,
   po odjeljcima oglednog; ogledni nosi brojke Karlovca i ne prepravlja se.
7. Gotov projekt ide u mapu grada na SharePointu (`<n>_<Grad>/4_Power_BI/`) uz korisnikovo
   odobrenje, kao i svaki drugi upis na SharePoint. U ovaj repozitorij ne ide.

## Ograničenja
- Claude ne može pokrenuti Power BI Desktop: može generirati i provjeriti datoteke (JSON
  valjanost, reference na listove Mastera), ali otvaranje i *Refresh* radi korisnik.
- Format PBIP/PBIR Microsoft razvija; ako Desktop javi grešku sheme, provjeri aktualnu
  dokumentaciju Microsofta (*Power BI Desktop projects*) — ne nagađaj nazive svojstava.
