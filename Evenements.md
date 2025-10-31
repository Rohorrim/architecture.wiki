# 🔔 Gestion des événements

Comment le projet réagit à un mouvement sur un compte, **sans que le service métier ne sache qui réagit** (pattern *Observer*).
C'est l'exercice 5 du TP ([[Exercices]]).

[[Home]] > Événements

---

## 🎯 Ce que ça fait, concrètement

Quand un **utilisateur** crée ou modifie un compte :

1. le compte est enregistré (la réponse HTTP part immédiatement) ;
2. en tâche de fond, une **ligne d'historique** est ajoutée au compte ;
3. en tâche de fond aussi, si le solde est **négatif**, **5 € d'agios** sont prélevés (`MONTANT_AGIOS` dans `ComptesService`) ;
4. ce prélèvement est lui-même un événement de type `AUTOMATIQUE` : il est inscrit dans l'historique, mais **ne redéclenche pas** d'agios.

---

## 🧩 Les acteurs

| Rôle | Classe | Package |
|---|---|---|
| **Déclaration** (quoi publier) | annotation `@MouvementCompteObserver` posée sur les méthodes de service | `business/comptes/annotations` |
| **Type** de mouvement | `MouvementCompteType` : `UTILISATEUR` ou `AUTOMATIQUE` | `business/common/model` |
| **Événement** | `MouvementCompteEvent` (étend `ApplicationEvent`) : client, compte, message, type | `infrastructures/events/comptes/model` |
| **Publication** | `MouvementCompteEventPublisher` — un **aspect** Spring AOP (`@AfterReturning`) | `infrastructures/events/comptes` |
| **Observeur 1** | `MouvementCompteEventListener` — ajoute le message à l'historique | `interfaces/events/comptes` |
| **Observeur 2** | `AgiosEventListener` — applique les agios si type `UTILISATEUR` | `interfaces/events/comptes` |
| **Asynchronisme** | `@EnableAsync` sur `ArchitectureApplication` + `@Async` sur les listeners | — |

---

## 🔍 Le code, pas à pas

### 1. Le service *déclare* qu'un événement doit partir

```java
// business — ComptesServiceValidator
@MouvementCompteObserver(
        message = "Création du compte",
        type = MouvementCompteType.UTILISATEUR,
        compteIdentifierExpression = "#p1.identifier"      // expression SpEL : identifiant du 2ᵉ paramètre
)
public Compte create(final UUID clientIdentifier, final Compte newCompte) { … }
```

Valeurs par défaut : `clientIdentifierExpression = "#p0"` (1ᵉʳ paramètre) et `doesPublish = "true"`.
Pour `applyAgiosIfNeeded`, `doesPublish = "#result"` : **on ne publie que si des agios ont réellement été prélevés**.

> L'annotation est posée sur `ComptesServiceValidator.create` **et** sur `ComptesService.create`. Seul l'appel qui passe par le proxy
> Spring est intercepté : l'appel `super.create(...)` depuis le validateur ne l'est pas, donc un seul événement part, avec le
> message de la classe `Validator`.

### 2. L'aspect *publie* après le succès

```java
// infrastructures/events — MouvementCompteEventPublisher
@AfterReturning(value = "@annotation(observer)", returning = "result", argNames = "joinPoint,observer,result")
public void publierMouvement(JoinPoint joinPoint, MouvementCompteObserver observer, Object result) {
    // évalue doesPublish ; si vrai, évalue les expressions SpEL, puis :
    publisher.publishEvent(new MouvementCompteEvent(this, clientId, compteId, observer.message(), observer.type()));
}
```

`@AfterReturning` : rien n'est publié si la méthode lève une exception (client inconnu par exemple).

### 3. Les listeners *réagissent*, en parallèle

```java
// interfaces/events — AgiosEventListener
@Async
@Override
public void onApplicationEvent(final MouvementCompteEvent event) {
    if (event.getType() != null && !MouvementCompteType.AUTOMATIQUE.equals(event.getType())) {   // anti-boucle
        comptesService.applyAgiosIfNeeded(event.getClientIdentifier(), event.getCompteIdentifier());
    }
}
```

Les listeners implémentent `ApplicationListener<MouvementCompteEvent>` (variante « historique » de `@EventListener`).

L'**anti-boucle** est essentiel : sans lui, prélever des agios publierait un événement qui prélèverait des agios…

---

## 🔁 Scénario complet

```
PATCH /clients/C/comptes/A   {"solde": -50}
   │
   ▼ ComptesServiceValidator.update()   (@MouvementCompteObserver, UTILISATEUR)           ← HTTP 204
   │
   ▼ aspect → MouvementCompteEvent(C, A, "Mise à jour d'un compte", UTILISATEUR)
        ├──► MouvementCompteEventListener : historique += "Mise à jour d'un compte"
        └──► AgiosEventListener           : solde -50 < 0 → solde = -55
                                              └─► aspect (doesPublish = #result = true)
                                                  → MouvementCompteEvent(…, "Application automatique des agios", AUTOMATIQUE)
                                                       ├──► MouvementCompteEventListener : historique += "Application automatique des agios"
                                                       └──► AgiosEventListener           : AUTOMATIQUE → ignoré
```

---

## ⚖️ Ce qui est bien, ce qui est à discuter

**Bien**
- Le service ne connaît ni les listeners ni Spring Events : ajouter un observeur (audit, notification…) ne le modifie pas.
- Les listeners appellent des **services métier** : la logique reste dans `business`.

**À discuter**
- 🔸 **Couplage caché** : l'annotation est dans `business`, mais son *sens* n'existe que grâce à un aspect de `infrastructures`.
  Et `MouvementCompteEvent` (dans `infrastructures`) est importé par `interfaces` : voir [[Architecture]].
- 🔸 **Flux invisible** : à la lecture de `create()`, rien n'indique les effets de bord asynchrones.
- 🔸 **Concurrence** : les deux listeners lisent puis réécrivent le `Client` **complet** en parallèle. Une mise à jour peut en écraser
  une autre (*lost update*) ; le risque existe dès que deux événements se suivent de près.
- 🔸 **Deux beans du même type** : `ComptesService` et `ComptesServiceValidator` (sous-classe) sont tous deux des beans.
  Les listeners injectent `ComptesService` : Spring tranche grâce au **nom** du paramètre (`comptesService`). Renommer ce paramètre
  casserait le démarrage.
- 🔸 **Erreurs silencieuses** : une exception dans un listener `@Async` ne remonte pas à l'appelant HTTP.
- 🔸 **Tests** : il faut attendre le résultat asynchrone (Awaitility) plutôt qu'asserter immédiatement. Voir [[Tests]].

---

## 🧗 Pistes d'exercice

1. Ajouter un 3ᵉ listener d'**audit** qui journalise chaque événement. Combien de fichiers existants modifiez-vous ? (Aucun attendu.)
2. Remplacer `ApplicationListener` par `@EventListener` : quel gain de lisibilité ?
3. Provoquer un *lost update* (deux PATCH rapprochés) puis le corriger avec un champ `@Version` côté MongoDB.

---

[[Home]] | ← [[Validation]] | [[Design-Patterns]] →
