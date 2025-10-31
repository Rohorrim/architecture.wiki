# 🔌 API REST

Base : `http://localhost:8080/api/imt/v1`. Corps en JSON. Contrôleurs : `ClientsController` et `ComptesController`.

[[Home]] > API REST

---

## 👤 Clients

| Méthode | URL | Succès | Description |
|---|---|---|---|
| `GET` | `/clients` | 200 | liste des clients |
| `GET` | `/clients/{idClient}` | 200 | un client |
| `POST` | `/clients` | 201 | créer |
| `PATCH` | `/clients/{idClient}` | 204 | modifier (partiel) |
| `DELETE` | `/clients/{idClient}` | 204 | supprimer |

```bash
curl -X POST http://localhost:8080/api/imt/v1/clients -H "Content-Type: application/json" \
     -d '{"lastname":"Dupont","firstname":"David","genre":"HOMME"}'
# → 201 {"identifier":"0e5f…","lastname":"Dupont","firstname":"David","genre":"HOMME"}

curl -X PATCH http://localhost:8080/api/imt/v1/clients/<id> -H "Content-Type: application/json" -d '{"firstname":"Dave"}'
# → 204, seuls les champs envoyés changent
```

`genre` : `HOMME`, `FEMME` ou `NON_COMMUNIQUER`.

---

## 💳 Comptes

| Méthode | URL | Succès | Description |
|---|---|---|---|
| `GET` | `/clients/{idClient}/comptes` | 200 | comptes du client |
| `GET` | `/clients/{idClient}/comptes/{idCompte}` | 200 | un compte |
| `POST` | `/clients/{idClient}/comptes` | 201 | créer |
| `PATCH` | `/clients/{idClient}/comptes/{idCompte}` | 204 | modifier (nom, type, solde) |
| `DELETE` | `/clients/{idClient}/comptes/{idCompte}` | 204 | supprimer |

```bash
curl -X POST http://localhost:8080/api/imt/v1/clients/<idClient>/comptes -H "Content-Type: application/json" \
     -d '{"name":"Courant","type":"COMPTE_COURANT"}'
# → 201 {"identifier":"1d9c…","name":"Courant","type":"COMPTE_COURANT","solde":0.0}

curl -X PATCH http://localhost:8080/api/imt/v1/clients/<idClient>/comptes/<idCompte> \
     -H "Content-Type: application/json" -d '{"solde":-50.0}'
```

- `type` : `COMPTE_COURANT`, `LIVRET_A` ou `LDDS`.
- Le **solde initial est toujours `0.0`** : un champ `solde` envoyé au `POST` est ignoré. Le solde se modifie par `PATCH`.
- L'historique n'apparaît pas dans les réponses ; il est stocké en base.
- Après un `POST` ou un `PATCH` de compte : historique et agios sont traités en tâche de fond ([[Evenements]]).
  Si le solde est négatif, relire le compte une seconde plus tard montre `-55.0` au lieu de `-50.0`.

---

## ❌ Erreurs

Toutes les erreurs ont le même format :

```json
{ "type": "ConflictValidationException", "message": "Un client ayant ses infos existe déjà : …",
  "timestamp": "2026-12-10T19:00:00", "path": "/api/imt/v1/clients" }
```

| Situation | Code | `type` |
|---|---|---|
| genre/type inconnu, nom invalide, champ manquant | 400 | `ConstraintValidationException` |
| client en double / compte en double (même nom **et** type) | 409 | `ConflictValidationException` |
| client introuvable (`GET`, `PATCH`, création de compte) | 404 | `NotFoundValidationException` |
| identifiant qui n'est pas un UUID | **500** | `IllegalArgumentException` |
| compte introuvable (`GET`, `PATCH`) | **500** | `RuntimeException` |

Les deux lignes en gras sont des **limites connues** du projet (traduction en 404/400 absente). Un bon exercice : les corriger.
Voir [[Validation]].

---

## 🧪 Collection Postman

`externals/postman/architecture.postman_collection.json` : Fichier → Import. Elle contient les appels ci-dessus.

---

[[Home]] | ← [[Technologies]] | [[Modeles-Donnees]] →
