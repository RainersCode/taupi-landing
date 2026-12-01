---
layout: "~/layouts/Legal.astro"
title: "Privātuma politika"
description: "Kā Taupi vāc, izmanto un aizsargā tavus datus — glabāšana Eiropas Savienībā, šifrēšana, tavas GDPR tiesības un kontakti jautājumiem."
updated: "2026-12-01"
version: "2.4"
locale: "lv"
---

## 1. Kas mēs esam

Taupi ("mēs", "mūs", "lietotne") ir personīgo budžetu un izdevumu sekošanas lietotne, kuru pārvalda taupi.eu.

- **Kontakts:** info@taupi.eu

Mēs esam **datu pārzinis** attiecībā uz personas datiem, ko apstrādājam par tevi. Ja vēlies izmantot kādu no zemāk aprakstītajām tiesībām vai tev ir jautājumi par šo politiku, raksti uz iepriekš norādīto e-pastu.

## 2. Kādus datus mēs vācam

Mēs apzināti turam datu vākšanu minimālu.

### Dati, ko sniedz, izveidojot kontu
- **E-pasta adrese** — pierakstam un paroles atjaunošanai.
- **Parole** — glabājas tikai kā sālīts hash mūsu autentifikācijas pakalpojumā (Supabase Auth). Mēs nekad neredzam tavu paroli atvērtā formā.
- **OAuth identifikators** (pēc izvēles) — ja pierakstīsies ar Google vai Apple, no šī pakalpojuma saņemam stabilu lietotāja ID un tavu e-pastu. Mēs **nepieprasām** piekļuvi taviem kontaktiem, kalendāram, ierakstiem vai citiem datiem no šiem pakalpojumiem.

### Dati, ko ievadi, lietojot lietotni
- Mēneša ienākumi, fiksētās izmaksas, izdevumi, ieguldījumi, ilgtermiņa mērķi un piezīmes, ko pievieno ierakstiem.
- Profila signāli AI ieskatu pielāgošanai: vecuma diapazons, mājsaimniecības lielums, pilsēta un tavs galvenais finanšu mērķis. Šie ir neobligāti.
- **Attēlojamais vārds viktorīnas rezultātu tabulai** (pēc izvēles) — ja piedalies dienas viktorīnā, tavs izvēlētais vārds, punkti un sērija ir **redzami citiem Taupi lietotājiem** rezultātu tabulā. Ja vārdu neiestati, tu parādies kā anonīms "Spēlētājs #…" ieraksts. Vārdu jebkurā brīdī vari mainīt viktorīnas ekrānā. Tavi finanšu dati citiem lietotājiem nekad netiek rādīti.

### Lietošanas notikumi
- Mēs reģistrējam vienkāršus pirmās puses lietošanas notikumus — kad lietotne tiek atvērta un kuri ekrāni tiek apskatīti (piem., "atvērta Statistika"), kopā ar tava konta ID un laika zīmogu. To izmantojam, lai saprastu, kuras funkcijas tiek lietotas, un izveidotu iekšēju dienas aktivitātes kopsavilkumu izstrādātājam. Šie notikumi nekad nesatur tavu ierakstu summas, piezīmes vai saturu, nekad netiek nodoti trešajām pusēm un netiek izmantoti reklāmai.

### Dati no čeku skenēšanas (tikai ja izmanto)
- **Čeku attēli**, ko nofotografē vai augšupielādē OCR atpazīšanai.
- **Atpazītās preces, summas un veikala nosaukums**, kas izvilkti no šiem čekiem.
- Attēli tiek pārsūtīti uz mūsu čeku apstrādes pakalpojumu un Anthropic Claude API teksta atpazīšanai; **mēs nesaglabājam attēlu pēc apstrādes pabeigšanas**.
- **Čekā var būt informācija par veselību.** Ārsta, zobārsta vai aptiekas čeks var atklāt ziņas par tavu vai ģimenes locekļa veselību, un tajā var būt arī vārds un personas kods. Tie ir īpašas kategorijas personas dati (VDAR 9. pants). Šādu čeku apstrādājam tikai tad, ja tu pats izvēlies to skenēt, un tikai tam, lai atpazītu pirkumu tavam ierakstam. Ja nevēlies, lai šāds čeks nonāk pie AI pakalpojuma sniedzēja, ievadi izdevumu manuāli.

### Tehniskie dati
- **Ierīces / platformas identifikatori**, ko sniedz operētājsistēma (iOS / Android versija, ierīces modelis) — tikai avāriju izmeklēšanai un push paziņojumu maršrutēšanai, nekad reklāmai.
- **IP adrese** — mūsu API aizmugures sistēmā ļaunprātīgas izmantošanas novēršanai un pieprasījumu ierobežošanai; saglabājas žurnālos līdz 14 dienām.
- **Push paziņojumu žetons** (ja iespējosi paziņojumus) — maršrutēts caur Expo push pakalpojumu.

### Anonīmi kopienas cenu dati (tikai ja piekrīti)
Ja iestatījumos iespējosi "Dalīties ar cenām anonīmi", skenēto čeku preces — **veikals, preces nosaukums, cena, datums** — tiek pievienotas koplietotam katalogam, lai citi lietotāji varētu redzēt cenas dažādos veikalos. **Netiek pievienots lietotāja ID, e-pasts, ierīces ID vai atrašanās vieta.** Tu jebkurā brīdī vari šo izslēgt; jau ieguldītās rindas paliek katalogā, jo vairs nav piesaistāmas tev.

### Abonementa dati (tikai ja pērc Premium)
- Ja iegādājies Premium abonementu, pašu pirkumu apstrādā Apple (App Store) vai Google (Google Play) — **mēs nekad neredzam tavas kartes numuru vai maksājuma datus**. Mūsu abonementu pārvaldības pakalpojums RevenueCat saņem pseidonīmu lietotnes lietotāja ID un tava pirkuma/tiesību statusu, lai lietotne zinātu, ka Premium ir aktīvs.

### Ko mēs NEvācam
- Bankas konta datus vai darījumus. Mēs nekad nepieslēdzamies tavai bankai.
- Atrašanās vietas (GPS) datus.
- Kontaktus, kalendāru, SMS vai foto bibliotēku ārpus konkrētajiem attēliem, ko nodod čeku skenerim.
- Reklāmu identifikatorus (IDFA / GAID).
- Trešo pušu analītikas, reklāmas vai izsekošanas rīkus — vienīgie lietošanas dati ir augstāk aprakstītie pirmās puses notikumi, kas paliek mūsu pašu datubāzē.

## 3. Kāpēc apstrādājam tavus datus (mērķi un juridiskais pamats)

| Mērķis | Izmantotie dati | Juridiskais pamats (VDAR 6. un 9. pants) |
|---|---|---|
| Konta izveide un aizsardzība | e-pasts, paroles hash, OAuth ID | Līgums (6.(1)(b)) |
| Tavu finanšu ierakstu rādīšana | tavi ieraksti | Līgums (6.(1)(b)) |
| AI ieskatu un kopsavilkumu ģenerēšana | ieraksti + profila signāli | Leģitīmas intereses (6.(1)(f)) — pamatpakalpojuma sniegšana |
| Čeku attēlu apstrāde | attēls, kas nosūtīts AI pakalpojumam | Līgums (6.(1)(b)) — tu uzsāki skenēšanu |
| Čeku apstrāde, ja čekā ir informācija par veselību (ārsts, zobārsts, aptieka) | attēls un atpazītās pozīcijas | Nepārprotama piekrišana (9.(2)(a)) — tu pats izvēlies skenēt šādu čeku |
| Push paziņojumu sūtīšana (dienas atgādinājums, nedēļas kopsavilkums) | push žetons + ierakstu dati | Piekrišana (6.(1)(a)) — iespējo iestatījumos |
| Iemaksa anonīmajā cenu katalogā | prece / veikals / cena (bez lietotāja ID) | Piekrišana (6.(1)(a)) |
| Funkciju lietojuma izpratne (pirmās puses notikumi) | lietotnes atvēršanas, ekrānu skatījumi + konta ID | Leģitīmas intereses (6.(1)(f)) — produkta uzlabošana; jebkurā brīdī vari iebilst (skat. 8. sadaļu) |
| Premium abonementa pārvaldība | pseidonīms lietotāja ID + tiesību statuss | Līgums (6.(1)(b)) |
| Viktorīnas rezultātu tabulas rādīšana | attēlojamais vārds, punkti, sērija | Līgums (6.(1)(b)) — viktorīnai pievienojies brīvprātīgi |
| Ļaunprātīgas izmantošanas novēršana un drošība | IP + pieprasījuma metadati | Leģitīmas intereses (6.(1)(f)) |
| Atbildēšana uz juridiskiem pieprasījumiem | kas vajadzīgs | Juridisks pienākums (6.(1)(c)) |

Tu vari atsaukt piekrišanu jebkurā brīdī (push / cenu dalīšanai) iestatījumos. Piekrišanu veselības informācijas apstrādei atsauc, vienkārši vairs neskenējot šādus čekus; jau atpazītos ierakstus vari labot vai dzēst. Atsaukšana neietekmē apstrādi, kas jau notikusi.

## 4. Kas apstrādā tavus datus mūsu vārdā (apakšapstrādātāji)

Mēs izmantojam šādus pakalpojumu sniedzējus ("apstrādātājus"). Viņi apstrādā datus tikai pēc mūsu norādījumiem.

| Pakalpojuma sniedzējs | Ko dara | Atrašanās vieta | Aizsardzība |
|---|---|---|---|
| **Supabase** (Supabase, Inc.) | Datubāze + autentifikācija | ES (Frankfurte) | Datu apstrādes līgums; izvietots ES |
| **Anthropic** (Anthropic PBC) | Claude LLM čeku OCR un ieskatiem | ASV | Standarta līguma noteikumi; API dati netiek izmantoti modeļu apmācībai saskaņā ar Anthropic komerciālo politiku un tiek dzēsti 30 dienu laikā |
| **Vercel** (Vercel Inc.) | Mitina mūsu API galapunktus (čeku OCR proxy, ieskatu proxy) | ASV / ES | Standarta līguma noteikumi |
| **Apple Inc.** | "Sign in with Apple" identitātes pakalpojums | Īrija / ASV | Apple paša pārziņa/apstrādātāja noteikumi |
| **Google LLC** | "Sign in with Google" identitātes pakalpojums | Īrija / ASV | Google paša pārziņa/apstrādātāja noteikumi |
| **Expo, Inc.** | Push paziņojumu žetonu maršrutēšana (uz APNs / FCM) | ASV | Standarta līguma noteikumi |
| **RevenueCat, Inc.** | Abonementu pārvaldība (Premium tiesību statuss; bez maksājumu karšu datiem) | ASV | Standarta līguma noteikumi; datu apstrādes līgums |
| **Zoho Corporation** (Zoho Mail) | Mūsu atbalsta un pakalpojuma e-pastu sūtīšana un saņemšana (info@taupi.eu) | Eiropas Savienība | Izvietots ES (mail.zoho.eu); datu apstrādes līgums |

Ja pievienosim vai mainīsim apakšapstrādātāju, kas būtiski ietekmē tavus datus, atjaunināsim šo lapu un mainīsim versijas numuru augšā.

## 5. Starptautiskie datu pārsūtījumi

Tavi galvenie dati (konts, ieraksti, čeki apstrādes laikā) glabājas **Eiropas Savienībā** (Supabase Frankfurtē). Kad sūtām datus ārpus ES — piemēram, čeka attēlu uz Anthropic OCR vai push žetonu caur Expo — paļaujamies uz **ES Standarta līguma noteikumiem**, ko apstiprinājusi Eiropas Komisija, lai aizsargātu tavus datus.

## 6. Cik ilgi glabājam tavus datus

| Dati | Glabāšanas termiņš |
|---|---|
| Konts + finanšu ieraksti | Glabājas, kamēr tavs konts pastāv. Dzēsti **30 dienu** laikā pēc konta dzēšanas. |
| Supabase datubāzes dublējumkopijas | Rotētas ārā **90 dienu** laikā pēc dzēšanas. |
| Čeku attēli, kas nosūtīti AI | Mūsu sistēmās **netiek saglabāti**, atmesti uzreiz pēc apstrādes. Anthropic tos automātiski dzēš **30 dienu** laikā. |
| API / ļaunprātīgas izmantošanas žurnāli | **14 dienas** rotējoši. |
| Pirmās puses lietošanas notikumi (lietotnes atvēršanas, ekrānu skatījumi) | Glabājas, kamēr tavs konts pastāv; automātiski dzēsti kopā ar kontu. |
| Anonīmā cenu kataloga rindas | Glabājas neierobežoti depersonalizētā formā (nav piesaistāmas tev). |
| Klientu atbalsta e-pasti | **24 mēneši** no pēdējās sarakstes. |

## 7. Kā aizsargājam tavus datus

- Datu plūsma šifrēta pārsūtē (HTTPS / TLS 1.2+).
- Dati miera stāvoklī šifrēti ar Supabase.
- Rindu līmeņa drošība (RLS) datubāzē nozīmē, ka tikai tavs autentificētais konts var lasīt vai rakstīt tavās rindās — to nodrošina vaicājuma slānis.
- Mūsu API galapunkti ir ar pieprasījumu ierobežojumiem un prasa lietotnes noslēpumu; tos nevar izsaukt anonīmi no pārlūka.

Neviena sistēma nav 100 % droša. Ja kādreiz piedzīvosim datu noplūdi, kas skar tavus personas datus, paziņosim tev un uzraudzības iestādei 72 stundu laikā, kā prasa VDAR 33.–34. pants.

## 8. Tavas tiesības

Saskaņā ar VDAR tev ir tiesības:

- **Piekļūt** — saņemt kopiju datiem, ko par tevi glabājam (15. pants).
- **Labot** — labot neprecīzus datus (16. pants).
- **Dzēst** — dzēst kontu un visus saistītos datus (17. pants). Pieskaries Iestatījumi → Dzēst kontu vai raksti mums.
- **Ierobežot** — lūgt mums apturēt apstrādi (18. pants).
- **Pārnest** — saņemt savus datus mašīnlasāmā formātā (20. pants). Pieskaries Iestatījumi → Eksportēt CSV vai raksti mums JSON eksportam.
- **Iebilst** — pret apstrādi, kas balstīta uz leģitīmām interesēm (21. pants).
- **Atsaukt piekrišanu** — push paziņojumiem vai cenu dalīšanai iestatījumos.
- **Netikt pakļautam lēmumam, kas balstīts vienīgi uz automatizētu apstrādi** (22. pants). Mūsu AI funkcijas ir informatīvas; tās nekad neatņem tev finanšu produktu vai pakalpojumu.

Lai izmantotu kādu tiesību, raksti uz **info@taupi.eu**. Atbildam 30 dienu laikā.

Ja uzskati, ka mēs nepareizi rīkojamies ar taviem datiem, vari iesniegt sūdzību **Datu valsts inspekcijai** — Elijas iela 17, Rīga, LV-1050, [dvi.gov.lv](https://www.dvi.gov.lv) — vai vietējā ES datu aizsardzības iestādē.

## 9. AI funkcijas — kas atstāj tavu ierīci

Kad lieto **AI ieskatus** vai **čeku skenēšanu**:

- Attiecīgie dati (tavu ierakstu kopsavilkums vai čeka attēls) tiek nosūtīti no tavas ierīces uz mūsu API aizmugures sistēmu (mitināta Vercel), kas tos pārsūta uz **Anthropic Claude API** caur TLS.
- Anthropic apstrādā pieprasījumu un atgriež rezultātu. Saskaņā ar Anthropic komerciālajiem API noteikumiem **tavi dati netiek izmantoti modeļu apmācībai**. Anthropic ievadi un rezultātus automātiski dzēš **30 dienu** laikā pēc saņemšanas; līdz tam tos glabā darbības un ļaunprātīgas izmantošanas novēršanas vajadzībām (skat. [Anthropic datu glabāšanas noteikumus](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) un [anthropic.com/privacy](https://www.anthropic.com/privacy)).
- AI rezultāts ir tikai informatīvs — tā **nav finanšu, nodokļu, ieguldījumu vai juridiska konsultācija**. Skat. Lietošanas noteikumus.
- Iesakām nelikt brīvā teksta laukos to, ko nevēlies, lai redzētu trešās puses pakalpojums (piem., personas kodus, medicīnisku informāciju).

## 10. Bērni

Taupi nav paredzēta bērniem, kas jaunāki par 16 gadiem (ES) vai 13 gadiem (ASV). Mēs apzināti nevācam datus no bērniem. Ja domā, ka bērns ir izveidojis kontu, raksti mums, un mēs to dzēsīsim.

## 11. Sīkdatnes, izsekošana, analītika

**Lietotnē** mēs **nelietojam** nekādus trešo pušu analītikas pakalpojumus, reklāmas tīklus, izsekošanas pikseļus vai starpaplikāciju identifikatorus. Vienīgie lietošanas dati, ko apstrādājam, ir 2. sadaļā aprakstītie pirmās puses notikumi (lietotnes atvēršanas un ekrānu skatījumi), kas paliek mūsu pašu datubāzē un nekad netiek nodoti vai pārdoti. Lietotne neizmanto sīkdatnes. iOS App Tracking Transparency neattiecas, jo mēs neizsekojam tevi citu uzņēmumu lietotnēs vai vietnēs.

**Vietnē taupi.eu:**

- **Apmeklējumu skaitīšana bez sīkdatnēm** (Vercel Web Analytics) — redzam, cik ir lapu skatījumu, bet neidentificējam nevienu apmeklētāju un neglabājam sīkdatnes.
- **X reklāmu pikselis — tikai ar tavu piekrišanu.** Ja vietnes apakšā izvēlies "Piekrītu", ielādējam X (bijušā Twitter) konversiju pikseli. Tas ļauj X un mums saprast, vai reklāmas X tīklā atved cilvēkus uz Taupi. Pikselis var iestatīt sīkdatnes un nosūtīt X informāciju par tavu apmeklējumu (piemēram, apmeklēto lapu, pārlūku un IP adresi); šos datus X apstrādā saskaņā ar savu privātuma politiku. Apstrādes pamats — tava piekrišana (GDPR 6. panta 1. punkta a) apakšpunkts). Ja izvēlies "Nepiekrītu" vai neizvēlies neko, pikselis netiek ielādēts.
- Piekrišanu vari atsaukt jebkurā brīdī — vietnes kājenē "Sīkdatņu iestatījumi". Pēc tam pikselis vairs netiek ielādēts; sīkdatnes, ko X jau iestatījis, vari izdzēst pārlūka iestatījumos.

## 12. Šīs politikas izmaiņas

Kad mainīsim politiku, mēs:

1. Mainīsim versiju un "Atjaunināts" datumu augšā.
2. Parādīsim paziņojumu lietotnē nākamajā atvēršanas reizē, ja izmaiņas ir būtiskas.

Aizstātās versijas glabājas Git vēsturē mūsu publiskajā repozitorijā caurspīdīguma labad.

## 13. Kontakti

- E-pasts: **info@taupi.eu**
