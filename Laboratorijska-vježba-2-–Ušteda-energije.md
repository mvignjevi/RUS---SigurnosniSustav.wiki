# Upravljanje potrošnjom energije mikrokontrolera (AVR – Arduino UNO)

Ova dokumentacija opisuje ispitivanje i implementaciju energetskih režima rada mikrokontrolera ATmega328P (Arduino UNO) korištenjem sleep modova, s ciljem smanjenja ukupne potrošnje energije.

## 1. Korišteni sleep modovi i uvjeti za buđenje

### Korišteni mod

- `SLEEP_MODE_PWR_DOWN` – najdublji sleep mod na AVR platformi.
- Sve periferije su isključene osim prekidne logike.

### Mehanizmi buđenja

- Eksterni prekid putem gumba na pin 2 (INT0), konfiguriran pomoću `attachInterrupt()`.
- Watchdog Timer – postavljen da generira interrupt svakih 8 sekundi.

### Detekcija izvora buđenja

Zastavice (`wakeUpByButton`, `wakeUpByWDT`) koriste se za razlikovanje izvora i upravljanje ponašanjem:

<table>
  <thead>
    <tr>
      <th>Izvor buđenja</th>
      <th>Radnja nakon buđenja</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Gumb</td>
      <td>LED svijetli 5 sekundi</td>
    </tr>
    <tr>
      <td>Watchdog Timer</td>
      <td>LED svijetli 1 sekundu</td>
    </tr>
  </tbody>
</table>

## 1.1 Implementacija – opis strukture i koda

Program je napisan u Arduino okruženju korištenjem jezika C++ i standardnih AVR biblioteka. Funkcionalnost je organizirana modularno, s jasnim razdvajanjem faza rada:

- **`setup()`**  
  Inicijalna funkcija koja:
  - Definira ulazno/izlazne pinove (`ledPin` i `buttonPin`)
  - Pokreće serijsku komunikaciju (`Serial.begin()`)
  - Postavlja eksterni prekid za gumb (`attachInterrupt()`)
  - Inicijalizira Watchdog Timer za buđenje svakih 8 sekundi
  - U početnoj fazi pali LED na 5 sekundi kako bi se označio start programa

- **`loop()`**  
  Glavna petlja sustava koja:
  - Provjerava zastavice (`wakeUpByButton` i `wakeUpByWDT`) koje označavaju izvor buđenja
  - Ovisno o zastavici, pali LED na određeno vrijeme:
    - 5 sekundi ako je buđenje gumbom
    - 1 sekunda ako je buđenje Watchdog timerom
  - Nakon obavljene radnje, sustav se ponovno šalje u sleep mod

- **`enterSleep()`**  
  Funkcija koja:
  - Postavlja `SLEEP_MODE_PWR_DOWN` kao režim spavanja
  - Omogućuje sleep putem `sleep_enable()`
  - Pokreće sleep (`sleep_cpu()`)
  - Nakon buđenja, sleep se onemogućava (`sleep_disable()`)

- **`wakeUp()` – ISR (prekidna rutina)**  
  Aktivira se prilikom pritiska na gumb. Sadrži jednostavan **debounce mehanizam** pomoću `millis()` funkcije kako bi se spriječilo višestruko buđenje zbog mehaničkog šuma tipke.

- **`WDT_vect` – ISR za Watchdog Timer**  
  Ova rutina se poziva kada istekne Watchdog Timer (8 sekundi), postavljajući zastavicu `wakeUpByWDT`.

- **`setupWatchdog()`**  
  Postavlja Watchdog Timer u režim **interrupt-only** (bez resetiranja), s vremenskim intervalom od 8 sekundi (najduži dostupni na AVR-u).

### Struktura kontrole toka:

1. Pokretanje uređaja
2. LED svijetli 5 sekundi (inicijalna indikacija)
3. Ulazak u sleep (`POWER_DOWN`)
4. Buđenje pomoću:
   - Eksternog prekida (gumb)
   - Watchdog timera
5. Izvršenje radnje (LED svijetli)
6. Povratak u sleep
7. Ponavljanje ciklusa

Ovakav pristup omogućuje vrlo nisku potrošnju energije i efikasno upravljanje radnim ciklusom mikrokontrolera bez kontinuiranog aktivnog rada.

---

## 2. Funkcionalna logika

<table>
  <thead>
    <tr>
      <th>Faza</th>
      <th>Opis</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Pokretanje</td>
      <td>LED svijetli 5 sekundi</td>
    </tr>
    <tr>
      <td>Sleep</td>
      <td>Mikrokontroler ulazi u sleep mod</td>
    </tr>
    <tr>
      <td>Buđenje</td>
      <td>LED svijetli 1 s (WDT) ili 5 s (gumb)</td>
    </tr>
    <tr>
      <td>Povratak u sleep</td>
      <td>Nakon aktivnosti, uređaj se vraća u sleep</td>
    </tr>
  </tbody>
</table>

---

## 3. Potrošnja energije (teorijska)

Wokwi simulator ne podržava simulaciju stvarne potrošnje, stoga su prikazane teorijske vrijednosti za ATmega328P.

<table>
  <thead>
    <tr>
      <th>Sleep mod</th>
      <th>CPU</th>
      <th>Periferije</th>
      <th>Oscilator</th>
      <th>Potrošnja</th>
      <th>Vrijeme buđenja</th>
      <th>Fleksibilnost</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Active</td>
      <td>On</td>
      <td>On</td>
      <td>On</td>
      <td>~15–20 mA</td>
      <td>–</td>
      <td>–</td>
    </tr>
    <tr>
      <td>Idle</td>
      <td>Off</td>
      <td>On</td>
      <td>On</td>
      <td>~5–10 mA</td>
      <td>&lt;1 ms</td>
      <td>Visoka</td>
    </tr>
    <tr>
      <td>Power-down</td>
      <td>Off</td>
      <td>Off</td>
      <td>Off</td>
      <td>~0.1 mA</td>
      <td>~2 ms</td>
      <td>Srednja</td>
    </tr>
    <tr>
      <td>Standby</td>
      <td>Off</td>
      <td>Off</td>
      <td>On</td>
      <td>~0.2 mA</td>
      <td>&lt;1 ms</td>
      <td>Niska</td>
    </tr>
  </tbody>
</table>

**Napomena:** Za stvarna mjerenja preporučuju se alati poput INA219 senzora, USB mjernih modula (UM25C), Otii Arc ili Nordic PPK2.

---

## 4. Savjeti za optimizaciju potrošnje energije

- Koristiti `POWER_DOWN` mod kada nisu potrebne periferije.
- Isključiti `Serial`, LED i senzore prije spavanja.
- Koristiti Watchdog Timer umjesto aktivnog čekanja (`delay()`).
- Implementirati softverski debounce za tipke.
- Ulaziti u sleep odmah nakon izvršene radnje.

---

## 5. Zaključak

Projekt pokazuje kako mikrokontroler može efikasno koristiti sleep modove za smanjenje potrošnje energije. `SLEEP_MODE_PWR_DOWN`, uz kombinaciju eksternog prekida i Watchdog timera, omogućava maksimalnu štednju energije bez gubitka funkcionalnosti.

Wokwi je korišten za testiranje funkcionalnosti.  
Za točnu analizu potrošnje energije potrebno je koristiti fizički mikrokontroler i mjerni alat.
