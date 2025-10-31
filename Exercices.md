# 🧗 Les exercices du TP

Le TP se construit **commit par commit** : chaque étape de l'historique Git correspond à un exercice. Le sujet complet est dans
`externals/TP.pdf` ; l'énoncé de chaque exercice est aussi dans le `README.md` du dépôt.

[[Home]] > Exercices

> 💡 Consultez l'historique avec `git log --reverse --oneline`, puis comparez votre travail au commit correspondant
> (`git show <hash>`). Ne regardez le commit **qu'après** avoir cherché.

---

## 🗺️ Progression

| # | Exercice | Commit | Ce que vous mettez en œuvre | Pages utiles |
|---|---|---|---|---|
| 1 | Ressources REST bouchonnées | `[feat] Création des ressources RESTFul bouchonnées` | contrôleurs, bons verbes et bons codes HTTP | [[API-REST]] |
| 2 | Contrôleurs métier | `[feat] Création des business` | première **séparation en couches**, mappers DTO ↔ modèle, stockage en mémoire | [[Architecture]] |
| 3 | Base de données | `[feat] Ajout de la BDD` | couche **infrastructure**, Spring Data MongoDB, entités et mappers | [[Modeles-Donnees]] |
| 4 | Validateurs | `[feat] Ajout des validateurs` | **Chain of Responsibility**, exceptions métier, `@RestControllerAdvice` | [[Validation]] |
| 5 | Lecteur / écrivain, file d'événements | `[feat] Ajout de la consommation d'une file` | **Observer**, AOP, événements Spring, `@Async`, anti-boucle | [[Evenements]] |
| 6 | Tests unitaires | `[feat] Ajout des TU` | Mockito, tests de chaque couche, non-régression | [[Tests]] |
| 6 | Tests d'intégration | `[feat] Ajout des TI` | `MockMvc` + **Testcontainers** (vraie base) | [[Tests]] |
| — | Sujet | `[doc] Ajout du sujet du TP` | `externals/TP.pdf` | — |

Les exercices 6 (TU et TI) correspondent à deux commits.

---

## 🔎 Points d'attention, étape par étape

**1 → 2.** Le stockage en `List`/`Map` dans le contrôleur est provisoire. L'enjeu est de voir **où doit vivre la logique** quand
le contrôleur ne doit plus la porter.

**3.** Notez le sens des dépendances : le service métier appelle `ClientsBddService`, et la couche BDD utilise les modèles du métier.
Les deux couches se connaissent **mutuellement**. Gardez ça en tête pour la suite ([[Architecture]]).

**4.** Une règle = une classe (`…ValidatorStep`). Pour ajouter une règle, vous n'écrivez qu'une classe et une ligne de chaînage.

**5.** Le piège de l'exercice : appliquer des agios **sans boucle infinie**. Prélever des agios modifie le compte, ce qui est un
mouvement… qui peut redéclencher des agios. La solution du projet : le **type** de mouvement (`UTILISATEUR` / `AUTOMATIQUE`).

**6.** Un test unitaire ne démarre ni Spring ni base. Un test d'intégration démarre tout, y compris une vraie base MongoDB
dans Docker.

---

## ➡️ Et après ?

Le dépôt [`architecture_hexagonal`](https://github.com/Narandil/architecture_hexagonal) reprend **la même application terminée**
et la réorganise en **ports & adapters**. C'est le sujet du cours suivant. Les deux dépôts offrent le même comportement
(mêmes URL, mêmes règles) : seule l'organisation du code change.

| Dans ce dépôt (couches) | Dans le dépôt hexagonal |
|---|---|
| `business/` | module `domain` |
| `infrastructures/bdd` (`ClientsBddService`) | module `adapters-out-bdd` (+ **port** `ClientStorageProvider` dans le domaine) |
| `infrastructures/events` (publisher) | module `adapters-out-writers` |
| `interfaces/rest` | module `adapters-in-rest` |
| `interfaces/events` (listeners) | module `adapters-in-listeners` |
| `ArchitectureApplication` | module `application` (composition) |

---

[[Home]] | [[Installation]] →
