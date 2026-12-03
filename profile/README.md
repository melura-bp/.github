<div align="center">

<img src="melura-znak.svg" alt="Melura" width="112" height="112">

# Melura

Zakazivanje termina za salone, sa posebnom aplikacijom za svaki salon.

[melura.vercel.app](https://melura.vercel.app)

</div>

---

Melura je platforma za zakazivanje u salonima. Svaki salon dobija svoju aplikaciju za iOS,
Android i web, sa svojim imenom, bojama i rječnikom. Klijent u njoj bira uslugu, osobu i
slobodan termin. Vlasnik i osoblje zahtjeve, kalendar i salon vode u Meluri, jednoj aplikaciji za
upravljanje salonom.

## Kako radi

1. Klijent u aplikaciji salona bira uslugu, osobu i slobodan termin.
2. Salon pregleda zahtjev i potvrdi ga, ručno ili automatski.
3. Klijent dobija potvrdu i podsjetnik pred termin, kao push obavijest.

Zahtjevi stižu u svako doba, a o terminu odlučuje salon.

## Za koga

| Vrsta salona | Primjeri usluga |
|---|---|
| Barber | šišanje, brada, brijanje |
| Beauty | frizura, kozmetika, nokti, obrve i trepavice |
| Zdravlje | masaža, fizioterapija |

## Šta dobija ko

| Klijent | Vlasnik salona | Osoblje |
|---|---|---|
| Zakazivanje u nekoliko koraka, u bilo koje doba | Pregled dana i zarade na jednom mjestu | Svoj raspored i kalendar |
| Izbor usluge, osobe i termina | Kartoteka klijenata sa historijom posjeta i nedolazaka | Pregled svojih zahtjeva i termina |
| Podsjetnici kao push obavijesti | Usluge, tim i radno vrijeme na jednom mjestu | Manje poziva i poruka |
| Recenzije i galerija radova salona | Aplikacija pod imenom salona | |

## Kako je napravljena

Jedan Flutter codebase i jedan multi-tenant backend. Novi salon je nova konfiguracija (ime,
boje, rječnik), ne novi projekat. Podaci svakog salona su odvojeni na nivou baze.

| Sloj | Tehnologija |
|---|---|
| Aplikacije | Flutter, za iOS, Android i web |
| Backend | Supabase: Postgres sa izolacijom po salonu, Auth, Storage |
| Obavijesti | Firebase Cloud Messaging |

## Kontakt

Ako želite vidjeti kako bi izgledala aplikacija vašeg salona, javite se:
[melura.vercel.app](https://melura.vercel.app) · [meluraapp@gmail.com](mailto:meluraapp@gmail.com)
