# ✅ Validation métier

Les règles sont appliquées dans la couche métier par une **chaîne d'étapes** (pattern *Chain of Responsibility*).

[[Home]] > Validation

---

## 🧩 Le mécanisme

### Une étape = une règle

```java
// business/common/validators/AbstractValidatorStep.java
public abstract class AbstractValidatorStep<T> {
    private AbstractValidatorStep<T> nextStep;

    public abstract void check(T toValidate) throws ValidationException;     // la règle, à écrire

    public ValidatorResult validate(T toValidate) {                          // déroulé de la chaîne
        Objects.requireNonNull(toValidate, "Impossible de valider un objet nul");
        try { this.check(toValidate); }
        catch (ValidationException e) { return ValidatorResult.invalid(e); } // échec → on s'arrête ici
        return nextStep != null ? nextStep.validate(toValidate) : ValidatorResult.valid();
    }

    public AbstractValidatorStep<T> linkWith(AbstractValidatorStep<T> next) { … }   // chaînage fluide
}
```

**La chaîne s'arrête à la première erreur** : l'appelant ne reçoit qu'un message à la fois.

### Utilisation

```java
// business/clients/ClientsServiceValidator.create(...)
new ConstraintValidatorStep<Client>()                              // 1. contraintes Jakarta (@NotNull, @Pattern…)
        .linkWith(new ClientAlreadyExistValidatorStep(this.service))  // 2. doublon ?
        .linkWith(new ClientGenreValidatorStep())                     // 3. genre connu ?
        .validate(newClient)
        .throwIfInvalid();                                         // lève l'exception de l'étape fautive

return super.create(newClient);                                    // seulement si tout est valide
```

---

## 📋 Les étapes existantes

| Étape | Vérifie | Exception |
|---|---|---|
| `ConstraintValidatorStep<T>` | annotations Jakarta Validation du modèle (voir [[Modeles-Donnees]]) | `ConstraintValidationException` |
| `ClientAlreadyExistValidatorStep` | pas de client avec mêmes nom, prénom (insensible à la casse) et genre | `ConflictValidationException` |
| `ClientGenreValidatorStep` | le genre n'est pas `INCONNU` | `ConstraintValidationException` |
| `CompteAlreadyExistValidatorStep` | pas de compte de même nom (insensible à la casse) **et** même type pour ce client | `ConflictValidationException` |
| `CompteTypeValidatorStep` | le type n'est pas `INCONNU` | `ConstraintValidationException` |

| Opération | Chaîne |
|---|---|
| Créer un client | Contraintes → Déjà existant → Genre |
| Modifier un client | Contraintes → Genre |
| Créer un compte | Contraintes → Déjà existant → Type |
| Modifier un compte | Contraintes → Type |
| Lire / supprimer | aucune validation |

> Un type ou un genre inconnu n'est **pas** rejeté à la conversion : `GenreEnum.fromOrDefault("xyz")` renvoie `INCONNU`, et c'est
> l'étape de validation qui refuse ensuite cette valeur. Les valeurs acceptables sont rappelées dans le message d'erreur.

---

## 🔗 Des exceptions aux codes HTTP

Toutes les exceptions de validation héritent de `ValidationException` (`RuntimeException`). `ControllerExceptionHandler`
(`@RestControllerAdvice`) les traduit :

| Exception | Code HTTP |
|---|---|
| `ConstraintValidationException` | 400 |
| `NotFoundValidationException` | 404 |
| `ConflictValidationException` | 409 |
| toute autre exception (`RuntimeException`, `IllegalArgumentException`…) | 500 |

Corps de réponse (`ExceptionOutput`) :

```json
{ "type": "ConstraintValidationException",
  "message": "Le genre communiqué ne correspond pas aux valeurs acceptables : HOMME, FEMME, NON_COMMUNIQUER",
  "timestamp": "2026-12-10T19:00:00", "path": "/api/imt/v1/clients" }
```

**Cas qui renvoient 500 (à connaître)** : identifiant qui n'est pas un UUID (`/clients/abc` → `IllegalArgumentException`) et compte
introuvable sur `GET`/`PATCH` (`RuntimeException` générique, alors que le client introuvable donne bien 404).

---

## 🏛️ Pourquoi `XxxServiceValidator extends XxxService` ?

`ClientsServiceValidator` hérite de `ClientsService`, surcharge `create` et `update` pour valider **puis** appeler `super`.
Les contrôleurs reçoivent la version validée. On parle parfois de *Decorator*, mais un décorateur GoF s'obtient par
**composition** (il *contient* le service décoré) ; ici c'est de l'**héritage**, plus proche d'un *Template Method*.

---

## ➕ Ajouter une règle (exemple)

*« Un client ne peut pas avoir deux comptes `LIVRET_A`. »*

1. Créer `LivretAUniqueValidatorStep extends AbstractValidatorStep<Compte>` dans `business/comptes/validators/` ;
   `check()` lève `new ConflictValidationException("…")` si le client en possède déjà un.
2. L'insérer dans `ComptesServiceValidator.create` : `.linkWith(new LivretAUniqueValidatorStep(this.service, clientIdentifier))`.
3. Écrire son test unitaire (voir [[Tests]]).

Aucun contrôleur à modifier : l'API renverra 409.

---

[[Home]] | ← [[Modeles-Donnees]] | [[Evenements]] →
