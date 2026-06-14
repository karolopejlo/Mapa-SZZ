# Mapování dat pro Mapa SZZ

Vstupní soubor `data.csv` má 976 záznamů a 128 sloupců. Redesign používá adapter v `assets/js/app.js`, který čte CSV a převádí jej na jednotný objekt `Location`.

## Primární mapování

| Cílové pole | Zdrojové sloupce | Poznámka |
|---|---|---|
| `id` | `Název` + `Zdrojový_řádek` | Stabilnější ID bude vhodné uložit do budoucí databáze. |
| `name` | `Název` | Hlavní název místa. |
| `address` | `Adresa / umístění`, fallback `Adresa_GPS` | Textová adresa pro detail. |
| `gpsAddress` | `Adresa_GPS` | Adresa použitá pro geokódování. |
| `region` | `Kraj` | Filtrace a přehled. |
| `source` | `Zdroj`, fallback `Jaký zdroj`, `Popis_zdroje` | Popis UPS / zdroje. |
| `contact` | `Kontakt`, fallback `Kontakt_mapy` | Kontakt pro servis. |
| `customer` | `Faktura na`, fallback `Hlavní kontakt`, `Kontakt` | Zatím jen provozní zobrazení; pro databázi oddělit zákazníka od kontaktu. |
| `lat` | `GPS_lat` | Číselná GPS šířka. |
| `lon` | `GPS_lon` | Číselná GPS délka. |
| `lastControl` | `Poslední_kontrola`, fallback `Poslední proběhlá kontrola` | Datum poslední kontroly. |
| `nextControl` | `Příští_kontrola`, fallback `Příští plánovaná kontrola` | Datum další kontroly. |
| `daysToControl` | `Dní_do_kontroly`, fallback `Dní do kontroly` | Vypočtené dny do kontroly. |
| `status` | `Stav_kontroly`, `Stav pro mapu`, `Barva_bodu` | Převod na interní stavy UI. |
| `tech` | `Serviska` | V CSV vyplněno jen u části záznamů. |
| `note` | `DŮLEŽITÁ POZNÁMKA`, fallback `Poznámky`, `Poznámky_mapy` | Pro detail a prioritizaci. |
| `raw` | celý řádek CSV | Dočasně zachováno kvůli zpětné kompatibilitě. |

## Interní stavy UI

| UI stav | CSV hodnota |
|---|---|
| `overdue` | `Po termínu` nebo červená barva |
| `urgent` | `Méně než 7 dnů` |
| `soon` | `7–30 dnů` |
| `later` | `30–60 dnů` |
| `ok` | `Více než 60 dnů` nebo zelená barva |
| `noTerm` | `Bez termínu` |

## Doporučený databázový model 2.0

### `locations`
- `id`
- `name`
- `address`
- `gpsAddress`
- `lat`
- `lon`
- `region`
- `gpsStatus`
- `gpsNote`
- `createdAt`
- `updatedAt`

### `devices`
- `id`
- `locationId`
- `sourceDescription`
- `sourceType`
- `yearManufactured`
- `placement`
- `warrantyOrServiceNote`

### `contacts`
- `id`
- `locationId`
- `nameOrText`
- `phone`
- `email`
- `role`

### `inspection_schedule`
- `id`
- `locationId`
- `lastInspectionDate`
- `nextInspectionDate`
- `daysToInspection`
- `status`
- `monthSlots`
- `watchBySzz`

### `service_records`
- `id`
- `locationId`
- `deviceId`
- `technicianId`
- `date`
- `result`
- `note`
- `createdAt`

### `protocols`
- `id`
- `serviceRecordId`
- `locationId`
- `protocolNumber`
- `payload`
- `pdfUrl`
- `createdAt`

### `photos`
- `id`
- `locationId`
- `serviceRecordId`
- `url`
- `caption`
- `uploadedBy`
- `createdAt`

### `audit_log`
- `id`
- `entityType`
- `entityId`
- `action`
- `before`
- `after`
- `userId`
- `createdAt`

## Doporučení

CSV ponechat jen jako importní / kompatibilní vrstvu. Pro provozní systém použít normalizovaný model výše, protože současný CSV kombinuje místo, zdroj, termíny, poznámky, fakturaci i servisní logiku do jednoho řádku.
