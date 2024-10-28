### 🛠️ Exercițiu 3 - Sistem de Validare a Utilizatorilor

#### 📔 Descriere
Creează un sistem simplu de validare a utilizatorilor pentru a verifica dacă un utilizator are un nume valid (cel puțin 3 caractere) și o parolă validă (cel puțin 8 caractere). Principiul DRY sugerează să eviți duplicarea logicii și să utilizezi metode comune pentru operațiuni repetitive.

#### ❓ Cerinte:

1. Sa se creeze o clasă User cu câmpurile username și password.

2. Sa se creeze o clasă **UserValidator** cu următoarele metode:
* **isUsernameValid(String username):** Verifică dacă username are cel puțin 3 caractere și returnează un boolean.
* **isPasswordValid(String password):** Verifică dacă password are cel puțin 8 caractere și returnează un boolean.
* **isUserValid(User user):** Verifică dacă atât username, cât și password sunt valide, utilizând metodele isUsernameValid și isPasswordValid.

3. În loc să se folosească metodele **isUsernameValid ** și **isPasswordValid ** în metoda isUserValid, să se duplice logica direct în **isUserValid**, astfel încât lungimea numelui și a parolei să fie verificată din nou. Aceasta va duce la duplicarea codului pentru aceleași verificări.

4. Sa se creeze o clasa Main pentru testarea clasei **UserValidator**.

5. Eliminati tot codul care duce la incalcarea principiului DRY.