# Dobrodošli na Wiki stranicu projekta **RUS — Sigurnosni sustav**

**Razvoj ugradbenih sustava**  
**Akademska godina 2024./2025**  
**Tehničko veleučilište u Zagrebu**

---

Ova Wiki dokumentacija prati izradu i razvoj projekta iz kolegija *Razvoj ugradbenih sustava* na Tehničkom veleučilištu u Zagrebu tijekom akademske godine 2024./2025.

Cilj projekta je dizajn i implementacija jednostavnog sigurnosnog sustava temeljenog na mikrokontroleru, koji koristi detekciju pokreta, zvučnu i vizualnu signalizaciju te optimizaciju potrošnje energije kroz rad s prekidima i sleep modom. Projekt se izrađuje i testira u simulacijskom okruženju Wokwi.

---
## Link na simulaciju

https://wokwi.com/projects/429157360097100801 

---
## Tim
**Maja Vignjević**

---

## Sadržaj dokumentacije
Wiki je podijeljen u sljedeća poglavlja:
1. **Opis projektnog zadatka** – kratak opis sustava, funkcije i ciljevi
2. **Analiza zahtjeva** – definirani funkcionalni i nefunkcionalni zahtjevi, dionici i aktori
3. **Specifikacija zahtjeva sustava** – detaljni obrasci uporabe i UML dijagrami
4. **Arhitektura sustava** – tehnički prikaz modula, sklopovlja i softverskih komponenti
5. **Testiranje** - opisani testni slučajevi i njihovi rezultati
6. **Zaključak** - osvrt na projekt
7. **Laboratorijske vježbe** – dokumentacija i simulacije vježbi unutar projekta

---

## Tehnički pregled
- **Tipovi komponenti**:
  - PIR senzor pokreta (HC-SR501)
  - LED signalizacija (ljubičasta LED dioda)
  - Zvučni aktuator (buzzer)
  - LCD zaslon 20x4 (I2C komunikacija)
  - IR prijemnik
  - IR daljinski upravljač
  - Fizičko tipkalo (za deaktivaciju alarma)
- **Platforma**:
  - Arduino Uno (mikrokontroler s podrškom za digitalne ulaze/izlaze i serijsku komunikaciju)
- **Alati i tehnologije**:
  - Arduino IDE (C/C++ programski jezik)
  - Wokwi simulator
  - UML dijagrami (PlantUML)

---

## Kontakt
**Autorica dokumentacije i implementacije:**  
[**mvignjevi@tvz.hr**](mailto:mvignjevi@tvz.hr)

---

> Napomena: Dokumentacija se redovito ažurira kroz tijek projekta. Dijagrami, kodovi i dodatni materijali nalaze se u pripadajućim poglavljima.
