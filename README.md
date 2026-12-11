# Integrácie a karty pre Home Assistant na Slovensku

Zoznam komunitných integrácií, aplikácií/doplnkov a kariet nástenky relevantných pre **Slovensko** v Home Assistante. 

---

## Počasie a výstrahy

### SHMÚ Weather (`ha-shmu`)
* **Popis:** Neoficiálna vlastná integrácia pre Home Assistant so slovenskými meteorologickými dátami od Slovenského hydrometeorologického ústavu (SHMÚ), vrátane aktuálnych pozorovaní, predpovedí/radarových dát a **CAP binárnych senzorov výstrah**. Stanicu a meracie miesto je možné vybrať.
* **Repozitár:** https://github.com/vaind/ha-shmu

### SHMÚ Integration (`3DRIK/ha-shmu`)
* **Popis:** HACS vlastná integrácia, ktorá načítava meteorologické dáta zo staníc SHMÚ (napríklad teplotu, vlhkosť, tlak, rýchlosť a smer vetra) spolu s URL adresami meteogramov.
* **Repozitár:** https://github.com/3DRIK/ha-shmu/

---

## Energie a trhy s elektrinou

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
* **Popis:** Custom integrácia, ktorá načítava slovenské ceny elektriny z OKTE Day-Ahead Market (DAM) (vrátane 15-minútových intervalov a min/avg/max senzorov) z verejného API OKTE.
* **Repozitár:** https://github.com/rgildein/okte-home-assistant

### OKTE Slovak Energy Market (`OKTE`)
* **Popis:** Custom integrácia pre slovenské dáta z trhu s elektrinou OKTE s Master a Calculator zariadeniami, detektormi okien s najnižšou/najvyššou cenou, failover priemermi a HTML cenovými tabuľkami.
* **Repozitár:** https://github.com/jozef-moravcik-homeassistant/OKTE


### SSD IMS (`baracudaz/ssd-ims`)
* **Popis:** Integrácia pre portál energetických dát SSD (ims.ssd.sk). Sťahuje údaje o spotrebe a dodávke elektriny a ukladá ich do Home Assistantu, kde ich zobrazí v paneli Energie — po hodinách, s históriou a voliteľne aj s nákladmi v eurách. Prináša hodinovú spotrebu a dodávku do siete v paneli Energie s históriou až 365 dní dozadu, náklady v eurách podľa vašich cien za vysokú (VT) a nízku tarifu (NT), mesačné stavy registrov VT/NT a maximálny výkon z elektromera, viac odberných miest naraz, každé s vlastným názvom. Portál zverejňuje údaje raz denne po polnoci, najnovšie údaje sú preto vždy za včerajšok. Podporuje pevné ceny, ceny VT/NT z entity (napr. z integrácie SSE eZóna) a presné hodinové náklady pre dvojtarifné sadzby s konfigurovateľnými hodinami VT.
* **Repozitár:** https://github.com/baracudaz/ssd-ims

### ZSDIS Diportal Client (`ha-apps`)
* **Popis:** Repozitár doplnkov/aplikácií pre Home Assistant pre používateľov na Slovensku s inteligentným elektromerom (IMS) v oblasti Západoslovenskej distribučnej (ZSDIS) používajúcich `diportal.sk`, sleduje spotrebu a synchronizuje HDO rozvrhy.
* **Repozitár:** https://github.com/matusk/ha-apps

---

## Sledovanie zásielok

### Slovenská Pošta (`ha-slovenska-posta`)
* **Popis:** Sleduje zásielky Slovenskej pošty. Nevyžaduje účet — stačí zadať číslo zásielky. Poskytuje senzory stavu pre každú zásielku, súhrnné senzory a servisné volanie (`slovenska_posta.track_parcel`) na pridanie zásielok.
* **Repozitár:** https://github.com/ha-parcel-integrations/ha-slovenska-posta

### Slovak Parcel Service (`ha-slovak-parcel-service`)
* **Popis:** Špecializovaná integrácia na sledovanie zásielok SPS. Podporuje viacero doručovacích PSČ (napr. domov a práca) a prispôsobuje frekvenciu dotazovania podľa stavu zásielky (napr. každých 15 minút v deň doručenia). Poskytuje súhrnné senzory ako „Incoming Parcels“ a „Next Delivery“.
* **Repozitár:** https://github.com/ha-parcel-integrations/ha-slovak-parcel-service

---

## Verejná doprava


### `ha-bratislava-mhd`
* **Popis:** Integrácia pre Home Assistant pre odchody bratislavskej MHD v reálnom čase (DPB / `imhd.sk`) doplnená o kartu nástenky.
* **Repozitár:** https://github.com/dmitthedazed/ha-bratislava-mhd

---

## Zber odpadu

### Waste Collection Schedule (`hacs_waste_collection_schedule`)
* **Popis:** Flexibilný systém pre harmonogram zberu odpadu s podporou slovenských poskytovateľov (napríklad KOSIT EAST / Fúra) na sledovanie dátumov vývozu a spúšťanie pripomienok.
* **Repozitár:** https://github.com/mampfes/hacs_waste_collection_schedule


---

