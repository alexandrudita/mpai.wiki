### ❗ Informatii generale
Toate detaliile legate de proiect sau examen sunt specificate in sectiunea cursului din [online.ase.ro](http://www.online.ase.ro). 

📧 alexandru.dita@csie.ase.ro
----
### 📚 Suport teoretic:
* [Seminar 1 - Principii de dezvoltare software](https://github.com/alexandrudita/mpai/wiki/Seminar-1-%E2%80%90-Principii-de-dezvoltare-software)
* [Seminar 2 ‐ Principii de design orientat obiect: SOLID](https://github.com/alexandrudita/mpai/wiki/Seminar-2-%E2%80%90-Principii-de-design-orientat-obiect:-SOLID)
* [Seminar 8-11 Spring MVC](https://github.com/alexandrudita/mpai/wiki/Spring-MVC)

#### ⚒️ Spring Data JPA Configuration - h2 database
```
spring:
  datasource:
    url: jdbc:h2:mem:mpaidb
    driver-class-name: org.h2.Driver
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: create
  h2:
    console:
      enabled: true
      path: /h2-console
```

#### 🔨 Predefined records
```
    private void init() {
        List<Course> courses = List.of(
                new Course("MPAI - Spring MVC", "Mr T", "totul despre modelul MVC implementat cu framekwork-ul Spring",
                        List.of(new Student("Popescu Ion", 23))),
                new Course("Java fundamentals", "Mr T", "hai sa invatam Java", List.of(new Student("Ionescu Maria", 22),
                        new Student("Voicu Daniel", 22)))
        );
        courseRepository.saveAll(courses);
    }
```

----
### ⚒️ Exercitii: 
* [Exercitiul 1 - YAGNI](https://github.com/alexandrudita/mpai/wiki/Exercitiul-1-%E2%80%90-YAGNI)
* [Exercitiul 2 - KISS](https://github.com/alexandrudita/mpai/wiki/Exercitiul-2-%E2%80%90-KISS)
* [Exercitiul 3 - DRY](https://github.com/alexandrudita/mpai/wiki/Exercitiul-3-%E2%80%90-DRY)
* [Exercitiul 4 - SOLID](https://drive.google.com/file/d/1Kk5mh9YNVN2IohAT-kHXPW9TYSLKuWQ7/view?usp=sharing)
----