### 🛠️ Exercițiu 1 - Sistem de Gestionare a Utilizatorilor

#### 📔 Descriere
Creează un sistem simplu de gestionare a utilizatorilor într-o aplicație Java, care să includă funcționalități de bază pentru adăugarea și ștergerea utilizatorilor. Principiul YAGNI (You Aren't Gonna Need It) sugerează să implementezi doar ceea ce este necesar în prezent, nu ce crezi că va fi necesar în viitor.

#### ❓ Cerinte:

1. Creează o clasă User cu câmpurile **id** și **name**.
2. Creează o clasă UserService care să aibă următoarele metode: _addUser(User user)_ - adaugă un utilizator într-o listă; _removeUser(int id)_ - sterge un utilizator după id; _getAllUsers()_ - returnează lista tuturor utilizatorilor.
3. Adaugă metode suplimentare în UserService, chiar dacă nu sunt folosite în acest moment: _updateUser(User user)_ - permite actualizarea informațiilor despre un utilizator; _findUserByName(String name)_ - permite căutarea unui utilizator după nume; _sortUsersByName()_ - sortează lista utilizatorilor după nume; _backupUsers()_ - simulează salvarea listei de utilizatori într-un fișier;
4. Creează o clasă Main în care să folosești UserService astfel: 
- creează un obiect UserService.
- adaugă cel puțin 3 utilizatori folosind metoda addUser.
- afișează lista de utilizatori folosind getAllUsers.
- sterge un utilizator folosind removeUser și afișează din nou lista.
- nu se adauga în Main metodele updateUser, findUserByName, sortUsersByName și backupUsers.
5. Eliminati tot codul care duce la incalcarea principiului YAGNI.