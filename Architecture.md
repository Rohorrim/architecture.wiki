# 🏗️ Architecture du projet

Une architecture **en couches** (*layered*) dans un seul module Maven. Cette page décrit l'organisation, le chemin d'une requête,
puis ce que cette architecture **ne garantit pas** (c'est ce qui motive l'architecture hexagonale).

[[Home]] > Architecture

---

## 🧱 Les trois couches

```
┌──────────────────────────────────────────────────────────┐
│  interfaces/        ClientsController, ComptesController │  ← entrée HTTP
│    rest/ , events/  AgiosEventListener, …Listener        │  ← entrée événements
└───────────────────────────┬──────────────────────────────┘
                            ▼
┌──────────────────────────────────────────────────────────┐
│  business/          ClientsService, ComptesService       │  ← règles métier
│                     validateurs, modèles, exceptions     │
└───────────────────────────┬──────────────────────────────┘
                            ▼
┌──────────────────────────────────────────────────────────┐
│  infrastructures/   ClientsBddService (MongoDB)          │  ← sortie : base,
│    bdd/ , events/   MouvementCompteEventPublisher        │    événements
└──────────────────────────────────────────────────────────┘
```

| Package | Contenu |
|---|---|
| `business/clients`, `business/comptes` | services, `…ServiceValidator`, modèles (`Client`, `Compte`, `Mouvement`), validateurs |
| `business/common` | enums, exceptions (`ValidationException` et ses 3 sous-classes), `AbstractValidatorStep`, `ValidatorResult` |
| `infrastructures/bdd` | `ClientsBddService`, `ClientRepository` (Spring Data), entités MongoDB, mappers |
| `infrastructures/events` | `MouvementCompteEventPublisher` (aspect AOP) et `MouvementCompteEvent` |
| `interfaces/rest` | contrôleurs, DTO `…Input` / `…Output`, `ControllerExceptionHandler` |
| `interfaces/events` | `MouvementCompteEventListener`, `AgiosEventListener` |

---

## 🔄 Le chemin d'une requête

`POST /api/imt/v1/clients`

```
ClientsController.create(ClientInput)
   │  ClientInput.convert(...)              DTO  →  modèle métier Client
   ▼
ClientsServiceValidator.create(Client)      valide (chaîne de validateurs), puis…
   ▼
ClientsService.create(Client)               …délègue à la version non validée
   ▼
ClientsBddService.save(Client)
   │  ClientBddMapper.to(...)               modèle métier  →  ClientEntity
   ▼
ClientRepository.save(...)                  MongoDB
```

Au retour, `ClientOutput.from(client)` construit la réponse. Les erreurs sont traduites en codes HTTP par
`ControllerExceptionHandler` (voir [[Validation]]).

Trois **modèles** coexistent, un par couche, avec des mappers entre eux : `ClientInput`/`ClientOutput` (REST),
`Client` (métier), `ClientEntity` (BDD). Ce découpage évite qu'un changement d'API ou de base ne touche le métier.

---

## ⚠️ Ce que les couches ne garantissent pas

Le schéma ci-dessus suggère que les dépendances vont toujours **vers le bas**. Le code montre autre chose. Mesuré avec un simple
`grep` des `import` :

| Constat | Mesure |
|---|---|
| `business` **importe** `infrastructures` | 6 classes : `ClientsService`, `ClientsServiceValidator`, `ComptesService`, `ComptesServiceValidator`, `ClientAlreadyExistValidatorStep`, `CompteAlreadyExistValidatorStep` |
| `infrastructures` **importe** `business` | 6 classes : `ClientsBddService`, les 3 mappers BDD, `MouvementCompteEvent`, `MouvementCompteEventPublisher` |
| `business` dépend de **Spring** | `@Service` sur les 4 services |
| `interfaces` importe `infrastructures` | les listeners utilisent `MouvementCompteEvent` |

Conséquences concrètes :

1. **Un cycle** entre `business` et `infrastructures` : le métier ne se compile pas sans la couche BDD, et réciproquement.
   Le service métier `ClientsService` possède un attribut de type `ClientsBddService`, **classe concrète** : on ne peut pas
   remplacer MongoDB sans modifier le métier.
2. **Le métier n'est pas isolé du framework** : `@Service` (Spring) et `@Log4j2` y sont présents.
3. **Rien n'empêche** d'ajouter demain un `import` de trop : la règle « on ne descend que d'une couche » n'est qu'une convention,
   aucun test ne la vérifie.
4. **Les tests unitaires du métier** doivent simuler une classe concrète d'infrastructure (`ClientsBddService`) avec Mockito.

> 🧗 **Exercice** : lancez `grep -rl "architecture.infrastructures" src/main/java/com/wgt/imt/architecture/business`
> et expliquez, pour chaque fichier, quelle dépendance vous inverseriez.

---

## ➡️ Vers l'architecture hexagonale

L'architecture hexagonale (*Ports & Adapters*) corrige exactement ces points :

- le métier déclare ce dont il a besoin sous forme d'**interface** (un *port*, ici `ClientStorageProvider`) ;
- la base de données **implémente** ce port (*adaptateur* sortant) : la dépendance est **inversée** ;
- le métier n'a plus aucune dépendance Spring ni MongoDB ;
- des **tests ArchUnit** vérifient automatiquement ces règles.

Le dépôt [`architecture_hexagonal`](https://github.com/Narandil/architecture_hexagonal) est cette même application réorganisée.
Correspondance des packages : voir [[Exercices]].

---

[[Home]] | ← [[Installation]] | [[Modeles-Donnees]] →
