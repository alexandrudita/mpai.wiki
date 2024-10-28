### 🛠️ Exercițiu 2 - Calculator Simplu

#### 📔 Descriere
Creează un calculator simplu care să poată efectua operații de bază (adunare, scădere, înmulțire și împărțire) folosind o clasă Calculator și o implementare clară și ușor de înțeles în Main. Principiul KISS sugerează menținerea soluției cât mai simplă și fără complexități inutile.

#### ❓ Cerinte:

1. Creează o clasă Calculator care să conțină următoarele metode:

* add(double a, double b): Returnează suma dintre a și b.
* subtract(double a, double b): Returnează diferența dintre a și b.
* multiply(double a, double b): Returnează produsul dintre a și b.
* divide(double a, double b): Returnează rezultatul împărțirii lui a la b. Dacă b este 0, returnează 0 și afișează un mesaj de eroare.

2. Pentru metodele de mai sus sa se implementeze urmatoarele functionalitati:
* add(double a, double b): Returnează suma dintre a și b, dar înainte de a returna rezultatul, verifică dacă a sau b sunt numere negative și afișează un mesaj diferit pentru fiecare caz.
* subtract(double a, double b): Returnează diferența dintre a și b, dar include o verificare pentru a vedea dacă a este mai mare decât b și, în funcție de rezultat, afișează un mesaj specific.
* multiply(double a, double b): Returnează produsul dintre a și b, dar adaugă o verificare pentru a vedea dacă rezultatul este par sau impar și afișează un mesaj corespunzător.
* divide(double a, double b): Returnează rezultatul împărțirii lui a la b. Dacă b este 0, returnează 0 și afișează un mesaj de eroare. În plus, verifică dacă a este mai mare decât 10 și afișează un mesaj suplimentar în acest caz.

3. Creează o clasă Main în care să se testeze toate metodele clasei Calculator

4. Elimina codul care duce la incalcarea principiului KISS