# Integrácie a karty pre Home Assistant pre Slovensko

Zoznam komunitných integrácií, doplnkov a kariet nástenky relevantných pre **Slovensko** do aplikácie Home Assistant.

## Obsah

- 🌦️ [Počasie a výstrahy](#️-počasie-a-výstrahy)
- ⚡ [Energie a trhy s elektrinou](#-energie-a-trhy-s-elektrinou)
- 📦 [Sledovanie zásielok](#-sledovanie-zásielok)
- 🚌 [Verejná doprava](#-verejná-doprava)
- 📆 [Kalendáre](#-kalendáre)
- 🗑️ [Zber odpadu](#️-zber-odpadu)
- 🚰 [Voda](#-voda)
- 📺 [TV program a kiná](#-tv-program-a-kiná)
- 🎙️ [Hlasoví asistenti](#️-hlasoví-asistenti)
- 🎓 [Vzdelávanie](#-vzdelávanie)
- ❤️ [Zdravie](#-zdravie)
---

## 🌦️ Počasie a výstrahy

### SHMÚ Weather (`ha-shmu`)
* **Popis:** Neoficiálna vlastná integrácia pre Home Assistant so slovenskými meteorologickými dátami od Slovenského hydrometeorologického ústavu (SHMÚ), vrátane aktuálnych pozorovaní, predpovedí/radarových dát a **CAP binárnych senzorov výstrah**. Stanicu a meracie miesto je možné vybrať.
* **Repozitár:** https://github.com/vaind/ha-shmu

### SHMÚ Integration (`3DRIK/ha-shmu`)
* **Popis:** HACS vlastná integrácia, ktorá načítava meteorologické dáta zo staníc SHMÚ (napríklad teplotu, vlhkosť, tlak, rýchlosť a smer vetra) spolu s URL adresami meteogramov.
* **Repozitár:** https://github.com/3DRIK/ha-shmu/

### SHMÚ Weather (`setrin/hass-shmu-integration`)
* **Popis:** Vlastná integrácia pre Home Assistant so slovenskými predpoveďami počasia od SHMÚ. Umožňuje výber mesta v UI pre merané aktuálne počasie, hodinové/denné predpovede a okresné výstrahy. Kombinuje modely ALADIN a ECMWF, poskytuje 9 doplnkových senzorov (teplotné a veterné minimá/maxi na 24 h) a dve entity výstrah (binárny senzor a úroveň aktívnej výstrahy 0–3). Nevyžaduje API kľúč.
* **Repozitár:** https://github.com/setrin/hass-shmu-integration

---

## ⚡ Energie a trhy s elektrinou

### SSE eZóna (`sse-ezona`)
* **Popis:** Integrácia pre zákaznícky portál SSE eZóna (ezona.sse.sk), portál Stredoslovenskej energetiky. Každé vybrané odberné miesto elektriny sa stane samostatným zariadením so senzormi pre koncovú cenu VT/NT (alebo JT) vrátane DPH, mesačnú platbu, sumu na úhradu, výšku zálohy a frekvenciu, sadzbu, poslednú faktúru (celková suma, nedoplatok/preplatok, dátum splatnosti) a fakturovanú spotrebu. Voliteľne importuje 15-minútové profilové údaje do hodinových dlhodobých štatistík pre panel Energie. Zohľadňuje odpočet adresnej energopomoci. 
* **Repozitár:** https://github.com/baracudaz/sse-ezona

### SSE Energy (`stullko/hacs-sse-energy`)
* **Popis:** HACS integrácia, ktorá sťahuje dáta o spotrebe elektriny z portálu SSE eZona priamo v Home Assistante a zobrazuje ich v paneli Energie (elektrická sieť) aj ako entity. Prihlasuje sa do SSE priamo (obchádza F5 WAF cez `curl_cffi`, ktorý sa nainštaluje automaticky). Nepotrebuje MQTT ani externý server. Všetky ceny a sadzby sa ťahajú naživo z API — nič nie je zadané natvrdo (VT/NT kWh, náklady, preplatok/nedoplatok). Poskytuje dlhodobé štatistiky pre panel Energie. Podporuje rozdelenie VT/NT alebo jeden kombinovaný zdroj.
* **Repozitár:** https://github.com/stullko/hacs-sse-energy

### SSE eZóna (`Isiala/ha-sse-ezona`)
* **Popis:** Importuje profily spotreby domácnosti z eZóny Stredoslovenskej energetiky do Home Assistantu. Automaticky načítava predchádzajúci miestny deň (predvolene po 06:00 Europe/Bratislava) a zobrazuje spotrebu v pôvodných dátumoch v zabudovanom paneli Energie. Sťahuje Excel profil SSE, overuje kompletné 15-minútové odpočty a konvertuje priemerné kW na kWh. Zvláda 23-, 24- a 25-hodinové miestne dni, opätovne kontroluje sedem dní kvôli korekciám a dobieha po výpadkoch. Importuje hodinové historické štatistiky Recorder. Poskytuje senzory Yesterday energy, Sync status a Last successful sync. Podporuje voliteľný HTTP CONNECT proxy pre SSE-only VPN trasu. 
* **Repozitár:** https://github.com/Isiala/ha-sse-ezona

### OKTE DAM (`okte-home-assistant`)
* **Popis:** Vlastná integrácia, ktorá načítava slovenské ceny elektriny z OKTE Day-Ahead Market (DAM) (vrátane 15-minútových intervalov a min/avg/max senzorov) z verejného API OKTE.
* **Repozitár:** https://github.com/rgildein/okte-home-assistant

### OKTE Slovak Energy Market (`OKTE`)
* **Popis:** Vlastná integrácia pre slovenské dáta z trhu s elektrinou OKTE s Master a Calculator zariadeniami, detektormi okien s najnižšou/najvyššou cenou, failover priemermi a HTML cenovými tabuľkami.
* **Repozitár:** https://github.com/jozef-moravcik-homeassistant/OKTE

### SSD IMS (`baracudaz/ssd-ims`)
* **Popis:** Integrácia pre portál energetických dát SSD (ims.ssd.sk). Sťahuje údaje o spotrebe a dodávke elektriny a ukladá ich do Home Assistantu, kde ich zobrazí v paneli Energie — po hodinách, s históriou a voliteľne aj s nákladmi v eurách. Prináša hodinovú spotrebu a dodávku do siete v paneli Energie s históriou až 365 dní dozadu, náklady v eurách podľa vašich cien za vysokú (VT) a nízku tarifu (NT), mesačné stavy registrov VT/NT a maximálny výkon z elektromera, viac odberných miest naraz, každé s vlastným názvom. Portál zverejňuje údaje raz denne po polnoci, najnovšie údaje sú preto vždy za včerajšok. Podporuje pevné ceny, ceny VT/NT z entity (napr. z integrácie SSE eZóna) a presné hodinové náklady pre dvojtarifné sadzby s konfigurovateľnými hodinami VT.
* **Repozitár:** https://github.com/baracudaz/ssd-ims

### ZSDIS Diportal Client (`ha-apps`)
* **Popis:** Repozitár doplnkov/aplikácií pre Home Assistant pre používateľov na Slovensku s inteligentným elektromerom (IMS) v oblasti Západoslovenskej distribučnej (ZSDIS) používajúcich `diportal.sk`, sleduje spotrebu a synchronizuje HDO rozvrhy.
* **Repozitár:** https://github.com/matusk/ha-apps

### ZSDIS Tariffs (`marek-polak/hacs-zdis-tariffs`)
* **Popis:** HACS integrácia, ktorá číta rozvrhy nízkej tarify (NT) domácností od Západoslovenskej distribučnej. Vyhodnocuje rozvrh v časovom pásme Europe/Bratislava a sprístupňuje aktuálnu tarifu a cenu elektriny. Poskytuje senzory aktuálnej tarify (nízka/vysoká), aktuálnej ceny elektriny v EUR/kWh, binárny senzor nízkej tarify, čas najbližšej zmeny tarify a odpočet do zmeny. Podporuje staršie HDO prijímače trvalo bežiace v zimnom čase. Senzor ceny je možné použiť v paneli Energie.
* **Repozitár:** https://github.com/marek-polak/hacs-zdis-tariffs

### ZSE Energia (`KriszDK/ha-zse-energia`)
* **Popis:** Neoficiálna integrácia pre zákaznícku zónu ZSE (Západoslovenská energetika, Slovensko) — fakturácia, platby, HDO tarifa, elektrina a plyn. Poskytuje senzory pre najbližšiu platbu a sumu, zálohu, spôsob platby, tarifu, posledné vyúčtovanie, najbližšie ročné vyúčtovanie, zostatok a mesačnú spotrebu. Obsahuje aj štatistiky platieb a vrátení peňazí do dlhodobých štatistík HA, pripravený dashboard (`dashboards/zse_dashboard.yaml`), HDO binárny senzor s presnými časmi prepínania a podporu plynu. Vyžaduje účet s e-mailom a heslom (bez Google/Facebook, MFA alebo captcha).
* **Repozitár:** https://github.com/KriszDK/ha-zse-energia

### FVE Card (`tomasbobala/solax-fve-card`)
* **Popis:** Animovaná karta energetického toku pre Home Assistant a SolaX (aj Huawei, Fronius, GoodWe, Deye, SolarEdge, Sunways) — FV stringy, invertor, batéria s ovládaním SOC, sieť a tarifa, spotrebiče a wallbox. Karta je dostupná v angličtine a slovenčine (automaticky podľa HA alebo vynútene), má vizuálny editor bez potreby YAML a objavuje entity integrácie `solax_modbus` automaticky. Obsahuje animované toky, predpoveď (Forecast.Solar / Solcast), denný profil, fázové zaťaženie, upozornenie na zastarané dáta a ďalšie. 
* **Repozitár:** https://github.com/tomasbobala/solax-fve-card  

---

## 📦 Sledovanie zásielok

### Slovenská Pošta (`ha-slovenska-posta`)
* **Popis:** Sleduje zásielky Slovenskej pošty. Nevyžaduje účet — stačí zadať číslo zásielky. Poskytuje senzory stavu pre každú zásielku, súhrnné senzory a službu (`slovenska_posta.track_parcel`) na pridanie zásielok.
* **Repozitár:** https://github.com/ha-parcel-integrations/ha-slovenska-posta

### Slovak Parcel Service (`ha-slovak-parcel-service`)
* **Popis:** Špecializovaná integrácia na sledovanie zásielok SPS. Podporuje viacero doručovacích PSČ (napr. domov a práca) a prispôsobuje frekvenciu dotazovania podľa stavu zásielky (napr. každých 15 minút v deň doručenia). Poskytuje súhrnné senzory ako „Incoming Parcels“ a „Next Delivery“.
* **Repozitár:** https://github.com/ha-parcel-integrations/ha-slovak-parcel-service

---

## 🚌 Verejná doprava

### `ha-bratislava-mhd`
* **Popis:** Integrácia pre Home Assistant pre odchody bratislavskej MHD v reálnom čase (DPB / `imhd.sk`) doplnená o kartu nástenky.
* **Repozitár:** https://github.com/dmitthedazed/ha-bratislava-mhd

---

## 📆 Kalendáre

### CZ/SK School & Work Calendar pro Home Assistant (`HA---CZ-SK-Kalendar`)
* **Popis:** Dynamický kalendár a senzory školských a pracovných dní pre Slovensko a Česko.
* **Repozitár:** https://github.com/joshuaaaaa/HA---CZ-SK-Kalendar

### Kalendár menín (`ha-meniny-kalendar`)
* **Popis:** Kalendár menín pre import do integrácie Miestny kalendár pre Home Assistant.
* **Repozitár:** https://github.com/dodog/ha-meniny-kalendar

---

## 🗑️ Zber odpadu

### Waste Collection Schedule (`hacs_waste_collection_schedule`)
* **Popis:** Flexibilný systém pre harmonogram zberu odpadu s podporou slovenských poskytovateľov (napríklad KOSIT EAST / Fúra) na sledovanie dátumov vývozu a spúšťanie pripomienok.
* **Repozitár:** https://github.com/mampfes/hacs_waste_collection_schedule

### Vylož Smeti FCC SK (`PeterPalenik/ha-vyloz-smeti`)
* **Popis:** Integrácia, ktorá sprístupňuje harmonogram zberu odpadu slovenskej FCC Vyloz Smeti (`vylozsmeti.kabernet.sk`) ako natívnu entitu `calendar`. Počas nastavenia vyberiete obec a nadchádzajúce vývozy pre všetky typy odpadu (komunálny, plast, papier, bio, sklo…) sa zobrazia na dashboarde, v automatizáciách aj v hlasových asistentoch. Nevyžaduje prihlásenie.
* **Repozitár:** https://github.com/PeterPalenik/ha-vyloz-smeti

### Odvoz odpadu (`khral07/homeassistant-odvoz-odpadu`)
* **Popis:** Vlastná integrácia, ktorá sleduje termíny odvozu odpadu na základe verejného `.ics` kalendára z odvoz-odpadu.eu. Pre každý typ odpadu vytvorí senzor s počtom dní do najbližšieho zberu a pridá súhrnný senzor „Najbližší zber“. Konfigurácia cez GUI, možnosť rekonfigurácie URL kalendára, uchovávanie posledných dobrých dát pri výpadku siete.
* **Repozitár:** https://github.com/khral07/homeassistant-odvoz-odpadu

---

## 🚰 Voda

### BVS – spotreba vody (`proocho/ha-bvs`)
* **Popis:** Neoficiálna integrácia spotreby vody zo zákazníckeho portálu BVS (Bratislavská vodárenská spoločnosť) do Home Assistanta, vrátane importu dlhodobej histórie spotreby. Číta rovnaké OData endpointy ako portál `zakaznik.bvsas.sk` (len GET požiadavky). Poskytuje entity pre odberné miesto (celková spotreba, stav vodomeru, posledný a plánovaný odpočet, spotreba za obdobie, ročná spotreba, referenčná spotreba) a samostatné zariadenia pre každý vodomer. Celá história sa importuje ako external statistics pre panel Energie.
* **Repozitár:** https://github.com/proocho/ha-bvs

---

## 📺 TV program a kiná

### Slovak TV Program (`joshuaaaaa/Slovak-TV-Program`)
* **Popis:** Integrácia pre sťahovanie TV programu slovenských televízií do Home Assistanta s týždenným programom a custom Lovelace kartou pre dashboard. Sťahuje program z open-epg.com, podporuje kanály RTVS Jednotka, Dvojka, :24, Šport, TV Markíza, Doma, Dajto, JOJ, JOJ Plus, WAU, Prima, TA3. Poskytuje detailné informácie o reláciách, automatickú aktualizáciu každých 6 hodín a custom kartu s možnosťou výberu počtu dní.
* **Repozitár:** https://github.com/joshuaaaaa/Slovak-TV-Program

### Tv-Program (`jerod33/Tv-Program`)
* **Popis:** Integrácia pre Home Assistant poskytujúca senzory TV programu pre české, slovenské, poľské, nemecké a ďalšie kanály (783 kanálov, z toho 85 slovenských). Program až 7 dní dopredu + včerajšok, jednoduché nastavenie cez sprievodcu, automatická aktualizácia každé 4 hodiny.
* **Repozitár:** https://github.com/jerod33/Tv-Program

### MojeKino (`pauci/ha-mojekino`)
* **Popis:** Integrácia pre Home Assistant, ktorá z programu kina urobí kalendár, plagát najbližšieho filmu a zoznam predstavení pre dashboard. Funguje s webmi kín postavenými na systéme MojeKino od spoločnosti Ticketware, ktorý používa množstvo slovenských kín (overené s Kino Akademik Banská Štiavnica, Kino Lumière Bratislava, Kino Mier Senec). Poskytuje kalendár predstavení, entitu s plagátom najbližšieho filmu a senzor programu s atribútom `screenings` pre Markdown karty.
* **Repozitár:** https://github.com/pauci/ha-mojekino

---

## 🎙️ Hlasoví asistenti

### Jarvis Voice (`ironlukas1/jarvis-voice`)
* **Popis:** Lokálny slovensky hovoriaci hlasový asistent: Whisper + lokálny LLM + Piper na Home Assistante. Beží celý na vlastnom hardvéri — žiadne audio ani dáta domu neopúšťajú LAN. Hovorí po slovensky, ovláda ~160 entít Home Assistanta, vyhľadáva na webe, pamätá si fakty o domácnosti a ovláda herný PC. Obsahuje STT router s failoverom, potvrdzovaciu bránu pre nebezpečné akcie, ochranu proti prompt injection a čitateľnú pamäť. Obsahuje benchmarking modelov pre slovenčinu.
* **Repozitár:** https://github.com/ironlukas1/jarvis-voice

---

## 🎓 Vzdelávanie

### EduPage agent (`LukasHorcicak/edupage-agent`)
* **Popis:** Lokálny agent, ktorý z EduPage iba číta údaje o deťoch (rozvrh, známky, Žiacka knižka, úlohy, správy, dochádzka, obedy) a sprístupňuje ich v Home Assistante ako senzory. Odpovedá na hlasové otázky po slovensky (37 typov otázok a 189 vetných variantov bez LLM). Obsahuje trvalý lokálny archív známok (SQLite), automatické termíny zo správ v kalendári, zálohy a monitoring zdravia agenta. Voliteľne zhrnutia správ robí lokálny LLM (Ollama) na vlastnej sieti — nič nejde do cloudu. Vyžaduje Linux server s Python 3.10+, Home Assistant s long-lived tokenom a rodičovský účet EduPage (bez 2FA).
* **Repozitár:** https://github.com/LukasHorcicak/edupage-agent

---

## ❤️ Zdravie
## ❤️ Zdravie

### Librelink (`dodog/librelink`)
* **Popis:** Integrácia pre Home Assistant, ktorá načítava údaje o hladine glukózy z aplikácie LibreLink (FreeStyle Libre) a sprístupňuje ich ako senzory pre zobrazenie na nástenke a v automatizáciách.
* **Repozitár:** https://github.com/dodog/librelink

---
