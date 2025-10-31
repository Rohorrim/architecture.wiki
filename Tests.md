# 🧪 Tests

C'est l'exercice 6 du TP ([[Exercices]]) : un commit pour les tests unitaires, un pour les tests d'intégration.

[[Home]] > Tests

---

## 🔺 Trois niveaux

| Niveau | Outils | Démarre Spring ? | Base réelle ? | Exemple |
|---|---|---|---|---|
| **Unitaire** | JUnit 5 + Mockito | non | non | `ClientsServiceTest`, `ClientGenreValidatorStepTest` |
| **Slice / contexte** | JUnit 5 | oui | non | `ArchitectureApplicationTests` (le contexte démarre) |
| **Intégration** | `MockMvc` + **Testcontainers** | oui | oui (MongoDB dans Docker) | `ClientsAndComptesControllerIntegrationTest` |

Les tests sont dans `src/test/java`, avec la **même arborescence de packages** que le code testé.

---

## 🗂️ Quoi est testé ?

| Couche | Tests |
|---|---|
| `business` | services (`ClientsServiceTest`, `ComptesServiceTest`…), `…ServiceValidatorTest`, chaque `…ValidatorStepTest`, `GenreEnumTest`, `TypeCompteEnumTest`, `CollectionImtUtilsTest` |
| `infrastructures` | `ClientsBddServiceTest` (repository et mapper simulés), `MouvementCompteEventPublisherTest` (l'aspect) |
| `interfaces` | `ControllerExceptionHandlerTest`, et l'intégration de bout en bout |

Pas de test unitaire pour les contrôleurs ni pour les listeners : ils sont couverts par le test d'intégration.

---

## ▶️ Lancer

```bash
mvn test                                                   # tout
mvn test -Dtest=ClientsServiceTest                         # une classe
mvn test -Dtest=ClientsAndComptesControllerIntegrationTest # intégration (Docker démarré)
```

**État actuel** : sans Docker, les ~128 tests unitaires passent ; le test d'intégration échoue avec
`Could not find a valid Docker environment`. Démarrez Docker Desktop, il passe (image `mongo:8.0.4`). La procédure d'installation sous Windows est dans `src/test/java/README.md`.

---

## 🔍 Le test d'intégration

```java
@SpringBootTest
@AutoConfigureMockMvc
@Testcontainers
class ClientsAndComptesControllerIntegrationTest {

    @Container
    private static final MongoDBContainer MONGO = new MongoDBContainer(DockerImageName.parse("mongo:8.0.4"));

    @DynamicPropertySource
    static void configureMongo(DynamicPropertyRegistry registry) {
        registry.add("spring.data.mongodb.uri", MONGO::getReplicaSetUrl);     // l'appli parle au conteneur
    }
    // @BeforeEach : on vide puis on insère deux clients ; @AfterEach : on nettoie
}
```

Il vérifie, via de vraies requêtes HTTP simulées : création, lecture, `PATCH` partiel (les champs non envoyés restent), suppression,
404 sur client inconnu, 400 sur genre inconnu, ainsi que les comptes (création, PATCH, isolation entre clients, 404 et 500). Les effets **asynchrones** (historique),
sont attendus avec **Awaitility** (attendre jusqu'à ce que la condition soit vraie) au lieu d'un `Thread.sleep`.

---

## ✅ Bonnes pratiques illustrées

- un test = un comportement, nommé `should…` ;
- Mockito pour isoler la couche testée ; `@ExtendWith(MockitoExtension.class)` ;
- tests paramétrés pour les enums (`fromOrDefault`, `from`) ;
- base réelle **jetable** en intégration : pas de dépendance à une installation locale.

## ⚠️ À améliorer (exercices)

- aucun test unitaire de contrôleur (`@WebMvcTest`) ni de listener ;
- aucun test n'empêche une dépendance interdite entre couches ([[Architecture]]). Le dépôt hexagonal ajoute des **tests ArchUnit** pour cela.

---

[[Home]] | ← [[Design-Patterns]] | [[Technologies]] →
