# Project

Aplikacja webowa do zarządzania projektami (projekty, sprinty, zadania, użytkownicy) — Spring Boot 2.2, Spring Data JPA, Thymeleaf, MySQL.
Status: projekt szkoleniowy / we wczesnej fazie (obecnie działa rejestracja użytkownika).

## Wymagania
- Java 8+ (sprawdzone na 21), Maven (lub `./mvnw`)
- MySQL 8 z bazą `project`

## Konfiguracja
Dane dostępowe do bazy podaje się zmiennymi środowiskowymi (nie commituj haseł):

| Zmienna | Domyślnie |
| --- | --- |
| `DB_URL` | `jdbc:mysql://localhost:3306/project?useSSL=false&serverTimezone=UTC` |
| `DB_USERNAME` | `root` |
| `DB_PASSWORD` | puste |

Uwaga: `spring.jpa.hibernate.ddl-auto=create-drop` kasuje schemat przy każdym starcie — nie używać na danych produkcyjnych.

## Uruchomienie i testy
```bash
DB_PASSWORD=... ./mvnw spring-boot:run
DB_PASSWORD=... ./mvnw verify   # test kontekstu wymaga działającego MySQL
```
