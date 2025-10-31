# 🛠️ Technologies

[[Home]] > Technologies

| Technologie | Version | Rôle |
|---|---|---|
| Java | 21 | langage (`switch` à motifs utilisé dans `ControllerExceptionHandler`) |
| Spring Boot | 3.5.6 | framework (parent Maven) |
| `spring-boot-starter-web` | — | API REST |
| `spring-boot-starter-validation` | — | Jakarta Validation (`@NotNull`, `@Pattern`) |
| `spring-boot-starter-data-mongodb` | — | accès MongoDB (`MongoRepository`) |
| `spring-boot-starter-aop` | — | aspect de publication d'événements |
| `spring-boot-starter-log4j2` | — | journalisation (Logback exclu), `@Log4j2` |
| Lombok | — | `@Builder`, `@Getter`, `@AllArgsConstructor`… (voir `lombok.config`) |
| MongoDB | version récente | base de données |
| Maven | 3.6.3+ | build |

**Tests** : JUnit 5, Mockito, Spring Test (`MockMvc`), **Testcontainers 2.0.5** (`mongo`), Awaitility. Voir [[Tests]].

**Un seul module Maven** : tout est dans `src/main/java/com/wgt/imt/architecture`. Le découpage en couches se fait par **packages**,
sans que le compilateur ne l'impose ([[Architecture]]).

---

[[Home]] | ← [[Tests]] | [[API-REST]] →
