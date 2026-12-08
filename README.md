# Project

Projekt szkoleniowy (2019–2020): aplikacja do zarządzania projektami (projekty, tablice, sprinty, zadania, użytkownicy z rolami) – Spring Boot 2.2, Spring Security, Spring Data JPA, Thymeleaf, MySQL.

## Konfiguracja bazy

| Zmienna | Domyślnie |
| --- | --- |
| `DB_URL` | `jdbc:mysql://localhost:3306/project?useSSL=false&serverTimezone=UTC` |
| `DB_USERNAME` | `root` |
| `DB_PASSWORD` | (puste) |

## Uruchomienie

```bash
export DB_PASSWORD=...
./mvnw spring-boot:run
```

`ProjectApplicationTests` wymaga działającego MySQL; testy jednostkowe: `./mvnw test -Dtest=UserServiceImplTest`.
