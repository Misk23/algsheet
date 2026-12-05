# AlgSheet

Jezik za pisanje zbirki algoritama za Rubikovu kocku, takozvanih alg sheet-ova.

Projekat iz predmeta Jezici specifični za domen (FTN Novi Sad, master SIIT, 2026/27).
Autor: Mihajlo Jovković, R2 43/20. Projekat radim samostalno.

Status: predlog teme.

## Motivacija

Ko hoće da slaže kocku na brzinu, mora da nauči gomilu algoritama napamet. Samo poslednji sloj u CFOP metodi ima 57 OLL i 21 PLL slučaj. Za svaki od njih postoji po nekoliko algoritama i ne koriste svi iste, nego svako vremenom izabere one koji mu leže u ruci. Taj lični izbor se čuva kao alg sheet, što je u suštini spisak algoritama sa sličicom slučaja pored svakog.

Gotovih spiskova ima po aplikacijama i sajtovima, ali ko hoće svoj, i dalje ga pravi ručno, u tabeli ili u nekom dokumentu. Sličice se prave posebnim alatom, pa se ubacuju jedna po jedna. Greške u kucanju tu niko ne hvata, tako da se pogrešan potez otkrije tek kad se algoritam proba na kocki i on ne uradi ono što treba.

Ideja je da se alg sheet piše kao običan tekstualni fajl. Alat onda svaki algoritam izvrši na simuliranoj kocki, proveri da li stvarno radi ono što autor tvrdi, i iz tog istog fajla napravi gotovu stranicu sa slikama.

## Primer

Ovako bi izgledao jedan manji sheet:

```
sheet "Moji algoritmi"
author "Mihajlo Jovković"

trigger desni  = R U R' U'
trigger sledge = R' F R F'

group "OLL: krst je rešen" : OLL {
    alg Sune     = R U R' U R U2 R'
    alg AntiSune = R U2 R' U' R U' R'
        alt        mirror Sune
        note "mirror Sune je isti slučaj, za levu ruku"
}

group "OLL: T oblici" : OLL {
    alg OLL45 = F desni F'
    alg OLL33 = desni sledge
}

group "PLL" : PLL {
    alg Tperm = desni R' F R2 U' R' U' R U R' F'
    alg Ua    = M2 U M U2 M' U M2
    alg Ub    = inverse Ua
    alg Hperm = (M2 U M2) U2 (M2 U M2)
}
```

Šta se dešava kad se ovaj fajl pusti kroz alat:

1. Trigeri, zagrade i transformacije se razviju u ravnu listu poteza. `F desni F'` tako postaje `F R U R' U' F'`, a `mirror Sune` postaje `L' U' L U' L' U2 L`.
2. Svaki algoritam se izvrši na simuliranoj kocki.
3. Proveri se da algoritam radi ono što tip grupe kaže. OLL ne sme da pokvari prva dva sloja. PLL ne sme ni to, a ne sme ni da promeni orijentaciju poslednjeg sloja.
4. Ako postoji `alt`, proveri se da rešava isti slučaj kao glavni algoritam.
5. Izbroje se potezi.
6. Napravi se stranica na kojoj svaki algoritam ima sliku svog slučaja.

Zašto su provere bitne najlakše se vidi na grešci. Recimo da u T permu poslednje `U'` otkucam kao `U`. Fajl je i dalje ispravno napisan i parser nema šta da zameri, ali alat javi:

```
Tperm: menja orijentaciju poslednjeg sloja (nije čist PLL)
```

## Koncepti jezika

| Koncept | Primer | Šta znači |
|---|---|---|
| Potez | `R`, `U'`, `F2`, `r`, `M`, `x` | okret jedne strane, široki potez, srednji sloj ili rotacija cele kocke |
| Zagrade sa ponavljanjem | `(R U R' U')3` | niz poteza u zagradi koji se ponavlja zadati broj puta |
| Komutator i konjugat | `[A, B]`, `[A: B]` | `A B A' B'`, odnosno `A B A'` |
| Triger | `trigger desni = R U R' U'` | niz poteza sa imenom, koristi se u drugim algoritmima |
| Referenca | `desni`, `desni'` | poziv trigera ili algoritma po imenu, sa `'` ide unazad |
| Transformacija | `mirror Sune`, `inverse Ua` | isti algoritam u ogledalu ili unazad |
| Grupa algoritama | `group "PLL" : PLL { ... }` | naslov u sheet-u i tip od kog zavisi šta se proverava |
| Algoritam | `alg Tperm = ...` | jedan slučaj i njegov glavni algoritam |
| Alternativa i napomena | `alt ...`, `note "..."` | još jedan algoritam za isti slučaj, odnosno slobodan tekst |

Notaciju za poteze, zagrade, komutatore i konjugate nisam izmišljao, pratim onu koja se u zajednici već koristi.

## Značenje i provere

Interpreter ima model kocke 3x3 na nivou nalepnica, pa je svaki potez jedna permutacija nalepnica.

Kao greška se prijavljuje:

- potez ili ime koje ne postoji
- dva algoritma sa istim imenom
- kružna definicija (npr. triger koji poziva samog sebe)
- algoritam koji ne poštuje tip svoje grupe
- alternativa koja ne rešava isti slučaj kao glavni algoritam

Upozorenje se dobija za stvari koje rade, ali verovatno nisu namerne:

- suvišni potezi: `U U` treba da bude `U2`, a `R R'` se samo poništi
- triger koji se nigde ne koristi

## Generatori

Predviđena su dva i oba se pokreću kroz `textx generate`:

```
textx generate primer.alg --target html
textx generate primer.alg --target trainer
```

`html` pravi sam alg sheet: stranicu za štampu ili za telefon, na kojoj uz svaki slučaj stoje slika, algoritam i broj poteza.

`trainer` pravi stranicu za vežbanje. Ona izbaci nasumičan slučaj iz sheet-a i poteze kojima se taj slučaj namešta na kocki, a algoritam pokaže tek kad se zatraži.

## Podrška za VS Code

Osnovni nivo je ekstenzija koja prepoznaje `.alg` fajlove i boji sintaksu.

Preko toga ide LSP server. Sa njim greške i upozorenja stižu dok se kuca, imena trigera i algoritama se dopunjuju, radi skok na definiciju, a kad se mišem pređe preko imena, vidi se razvijen algoritam i broj poteza.

## Tehnologije

Python i textX, Jinja2 za šablone, pygls za LSP server i pytest za testove. Paket se instalira pip-om, a jezik i generatori se registruju tako da rade kroz `textx` komandu.

## Plan rada

Redom:

1. Gramatika i primeri
2. Model kocke, izvršavanje i provere
3. Generator alg sheet-a
4. Generator trenera
5. VS Code ekstenzija sa bojenjem sintakse
6. LSP server
7. Pakovanje, testovi i dokumentacija

Zadatke vodim kao GitHub issues na Kanban tabli.

## Moguća proširenja

Ništa od ovoga ne ulazi u obim projekta, ali su to pravci u kojima jezik može da se nastavi:

- provera komutatora za slepo rešavanje, tj. da algoritam zamenjuje tačno ona tri dela koja su zadata
- zapis celog rešavanja (scramble i koraci) kao drugi jezik
- ocena koliko je algoritam pogodan za rešavanje jednom rukom
- druge slagalice (2x2, 4x4)

## Licenca

MIT
