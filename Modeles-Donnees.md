# 📘 Modèles de données

Chaque couche a **son** modèle : DTO (REST), modèle métier, entité (BDD). Des mappers font le lien.

[[Home]] > Modèles de données

---

## 🧱 Le modèle métier (`business`)

```
Client 1 ───── * Compte 1 ───── * Mouvement
```

### `Client`

| Champ | Type | Règle (Jakarta Validation) |
|---|---|---|
| `identifier` | `UUID` | non nul, généré par défaut |
| `lastname` | `String` | non nul, `^[a-z-A-Z ]{1,250}$` (lettres et espaces) |
| `firstname` | `String` | idem |
| `genre` | `GenreEnum` | non nul |
| `comptes` | `Collection<Compte>` | vide par défaut |

### `Compte`

| Champ | Type | Règle |
|---|---|---|
| `identifier` | `UUID` | non nul, généré par défaut |
| `name` | `String` | non nul, `^[a-z-A-Z1-9_-]{1,250}$` |
| `type` | `TypeCompteEnum` | non nul |
| `solde` | `Double` | `0.0` par défaut |
| `historique` | `Collection<Mouvement>` | vide par défaut |

### `Mouvement`

`identifier` (UUID), `date` (`LocalDateTime.now()` par défaut), `message`.

### Énumérations

| Enum | Valeurs acceptées | Valeur de repli |
|---|---|---|
| `GenreEnum` | `HOMME`, `FEMME`, `NON_COMMUNIQUER` | `INCONNU` |
| `TypeCompteEnum` | `COMPTE_COURANT`, `LIVRET_A`, `LDDS` | `INCONNU` |
| `MouvementCompteType` | `UTILISATEUR`, `AUTOMATIQUE` | — |

`fromOrDefault(String)` convertit sans lever d'exception ; `INCONNU` est ensuite refusé par une étape de validation ([[Validation]]).

> 🔍 **À noter** : le motif du nom de compte `[a-z-A-Z1-9_-]` exclut le chiffre **0** et les **espaces**. `"Compte 1"` est refusé
> (400), `"Compte10"` aussi. C'est probablement une coquille (`0-9` voulu) : un bon sujet de test.

### Classes immuables

Les modèles utilisent Lombok : `@Builder(toBuilder = true)`, champs `final`, pas de setter. Modifier un objet revient à en construire
un nouveau : `compte.toBuilder().solde(-50.0).build()`.

---

## 🗄️ Le stockage (`infrastructures/bdd`)

Une seule collection MongoDB, `clients`, qui **contient** comptes et mouvements (documents imbriqués) :

```json
{
  "_id": "0e5f1c9a-…",
  "lastname": "Dupont", "firstname": "David", "genre": "HOMME",
  "comptes": [
    { "identifier": "1d9c…", "name": "Courant", "type": "COMPTE_COURANT", "solde": -55.0,
      "historique": [ { "identifier": "…", "date": "2026-12-10T19:00:00", "message": "Création du compte" } ] }
  ]
}
```

Entités : `ClientEntity` (`@Document(collection = "clients")`), `CompteEntity`, `MouvementEntity`. Les UUID sont stockés en `String`.
Mappers : `ClientBddMapper`, `CompteBddMapper`, `MouvementBddMapper`, qui étendent `AbstractBddMapper<T, E>` (`from` / `to`).

Conséquence : **tout passe par le client**. Modifier un compte = relire le client entier, remplacer le compte, réécrire le client
(voir la section concurrence de [[Evenements]]).

---

## 🌐 Les DTO (`interfaces/rest`)

| DTO | Champs |
|---|---|
| `ClientInput` | `lastname`, `firstname`, `genre` (String) |
| `ClientUpdateInput` | mêmes champs, **chacun optionnel** |
| `ClientOutput` | `identifier`, `lastname`, `firstname`, `genre` |
| `CompteInput` | `name`, `type` (le solde initial est **toujours 0**) |
| `CompteUpdateInput` | `name`, `type`, `solde`, chacun optionnel |
| `ComptesOutput` | `identifier`, `name`, `type`, `solde` (l'historique n'est **pas** exposé) |

### Le PATCH partiel : `UpdatableProperty`

Comment distinguer « le champ n'est pas envoyé » de « le champ est envoyé avec la valeur `null` » ? `UpdatableProperty<T>` mémorise
si le setter a été appelé :

```java
public void setName(String name) { this.name = UpdatableProperty.makesChanges(name); }   // appelé par Jackson
// …
.name(input.getName().defaultIfNotOverwrite(alreadySaved.getName()))   // garde l'ancienne valeur si absent
```

---

[[Home]] | ← [[Architecture]] | [[Validation]] →
