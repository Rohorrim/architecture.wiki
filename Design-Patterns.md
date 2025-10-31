# 🎨 Design Patterns

Les patterns présents dans le projet, et **où** les voir.

[[Home]] > Design Patterns

---

| Pattern | Où | À observer |
|---|---|---|
| **Chain of Responsibility** | `AbstractValidatorStep`, `…ValidatorStep` | chaque étape traite ou passe à la suivante via `linkWith` ([[Validation]]) |
| **Observer** | `MouvementCompteEvent` + listeners | le service ignore ses observeurs ([[Evenements]]) |
| **Aspect / AOP** | `MouvementCompteEventPublisher` | la publication est hors du code métier |
| **Template Method** | `…ServiceValidator extends …Service` | le validateur surcharge, valide, puis appelle `super` |
| **Builder** | `Client`, `Compte`, `Mouvement`, `…Output` (Lombok `@Builder`) | `toBuilder()` pour « modifier » un objet immuable |
| **Mapper** | `AbstractBddMapper` et ses sous-classes | `from` / `to` entre modèle métier et entité |
| **Repository** | `ClientRepository` (Spring Data) | le CRUD sans écrire de SQL ni de requête |
| **DTO** | `…Input` / `…Output` | ce que l'API expose ≠ le modèle métier |
| **Factory method** | `ValidatorResult.valid()` / `.invalid(e)`, `UpdatableProperty.empty()` | constructeurs nommés |
| **Null Object (léger)** | `Collections.emptySet()` par défaut | évite les `null` dans les collections |

---

## 🧭 Principes SOLID, où ?

- **S** — une classe = une responsabilité : une règle de validation = une classe.
- **O** — ouvert/fermé : ajouter une règle = ajouter une classe, sans modifier les autres.
- **L** — les étapes de validation sont interchangeables dans la chaîne.
- **I** — des classes ciblées (`ClientsService` / `ComptesService`), pas un service unique.
- **D** — ⚠️ **partiellement respecté** : le métier dépend de la classe concrète `ClientsBddService` et non d'une interface.
  C'est le point que l'architecture hexagonale corrige ([[Architecture]]).

---

## 🧗 Pour aller plus loin

1. Identifier un pattern **non utilisé** qui simplifierait le projet (*Strategy* pour les types de comptes ? *Specification* pour les règles ?).
2. Remplacer l'héritage `ClientsServiceValidator extends ClientsService` par de la **composition** (vrai *Decorator*). Que change-t-on dans les contrôleurs ?

---

[[Home]] | ← [[Evenements]] | [[Tests]] →
