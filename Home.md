# 🏦 Architecture Bancaire — Architecture en couches

Bienvenue sur le wiki du projet **Architecture Bancaire**, support du cours d'architecture logicielle (cycle ingénieur, IMT).
L'application gère des clients et leurs comptes bancaires. Son intérêt n'est pas le métier, volontairement simple, mais la
**façon dont le code est organisé** et les **patterns** qu'on y rencontre.

> 🧭 **Source de vérité** : le code. Ce wiki l'explique ; en cas de doute, ouvrez le fichier cité.

> 🔀 **Ce dépôt est le point de départ.** Le TP se construit **commit par commit** (voir [[Exercices]]). Le dépôt
> [`architecture_hexagonal`](https://github.com/Narandil/architecture_hexagonal) en est la **suite** : la même application,
> réorganisée en architecture hexagonale. La page [[Architecture]] explique pourquoi, et montre les défauts qui motivent ce passage.

---

## 🎯 Objectifs pédagogiques

- ✅ organiser une application en **couches** (interfaces → métier → infrastructure) ;
- ✅ appliquer des **design patterns** : Chain of Responsibility, Observer, Builder, Mapper, Template Method… ;
- ✅ écrire des **validateurs** chaînés et une gestion d'erreurs centralisée ;
- ✅ découvrir l'**architecture événementielle** (AOP + événements Spring, asynchrone) ;
- ✅ **tester** à trois niveaux : unitaire, intégration, et avec une vraie base (Testcontainers) ;
- ✅ repérer les **limites** d'une architecture en couches, pour comprendre l'intérêt de l'hexagonal.

---

## 📚 Parcours conseillé

1. [[Exercices]] — la progression du TP, un commit par étape
2. [[Installation]] — lancer MongoDB et l'application
3. [[Architecture]] — les couches, et ce qu'elles ne garantissent pas
4. [[Modeles-Donnees]] puis [[Validation]] — le métier et sa chaîne de validation
5. [[Evenements]] — la partie asynchrone (historique, agios)
6. [[Design-Patterns]] puis [[Tests]]

Pages de référence : [[API-REST]], [[Technologies]].

---

## ✨ Ce que fait l'application

- **Clients** : créer, lister, consulter, modifier (PATCH partiel), supprimer — avec validation métier.
- **Comptes** (rattachés à un client) : créer, lister, consulter, modifier, supprimer. Types : `COMPTE_COURANT`, `LIVRET_A`, `LDDS`.
- **Historique des comptes** : chaque création ou modification de compte ajoute une ligne d'historique (asynchrone).
- **Agios** : après une création/modification de compte faite par un utilisateur, si le solde est négatif, **5 €** d'agios sont
  prélevés automatiquement (asynchrone).

---

## 🚀 Démarrage rapide

```powershell
# 1. MongoDB (depuis la racine du dépôt)
./externals/start-mongo.ps1

# 2. Application (autre terminal)
mvn spring-boot:run
```

- API REST : `http://localhost:8080/api/imt/v1/clients`
- Collection Postman : `externals/postman/architecture.postman_collection.json`

Détails et dépannage : [[Installation]].

---

## 👨‍💻 Auteur

**Emmanuel WAGUET** — projet réalisé dans le cadre du cours d'Architecture Logicielle, IMT.
