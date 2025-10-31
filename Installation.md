# ⚙️ Installation et configuration

Lancer MongoDB et l'application en local, puis vérifier que tout répond.

[[Home]] > Installation

---

## ✅ Prérequis

| Outil | Version | Vérification |
|---|---|---|
| JDK | **21** | `java -version` |
| Maven | 3.6.3 ou plus | `mvn -v` |
| MongoDB | version récente (Community) | `mongod --version` |
| Docker *(optionnel)* | Docker Desktop démarré | `docker info` — **requis seulement** pour le test d'intégration |
| Postman *(optionnel)* | 12+ | collection `externals/postman/` |

---

## 🚀 Démarrage en 3 étapes

Depuis la racine du dépôt.

### 1. Démarrer MongoDB

**Option A — script fourni** (Windows, `mongod` dans le `PATH`) :

```powershell
./externals/start-mongo.ps1
```

Il lance `mongod --dbpath externals/mongo` : les données restent dans le dépôt (dossier `externals/mongo`, non versionné).
Si PowerShell refuse d'exécuter le script : `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.

**Option B — Docker** :

```bash
docker run -d --name mongodb -p 27017:27017 mongo:8
```

**Option C — service MongoDB déjà installé** sur `localhost:27017` : rien à faire.

### 2. Compiler et lancer l'application

```powershell
mvn spring-boot:run
```

Variante : un JAR exécutable.

```powershell
mvn clean package -DskipTests
java -jar target/architecture-0.0.1-SNAPSHOT.jar
```

### 3. Vérifier

```bash
curl http://localhost:8080/api/imt/v1/clients                       # → []
curl -X POST http://localhost:8080/api/imt/v1/clients -H "Content-Type: application/json" \
     -d '{"lastname":"Dupont","firstname":"David","genre":"HOMME"}'
```

API : voir [[API-REST]]. Collection Postman : `externals/postman/architecture.postman_collection.json`.

---

## 🔧 Configuration

`src/main/resources/application.properties` :

| Propriété | Valeur | Usage |
|---|---|---|
| `spring.application.name` | `architecture` | nom de l'application |
| `spring.data.mongodb.uri` | `mongodb://127.0.0.1:27017/architecture` | base MongoDB |
| `server.port` *(non défini)* | `8080` | port HTTP (défaut Spring Boot) |

Surcharger sans modifier le fichier :

```powershell
mvn spring-boot:run "-Dspring-boot.run.arguments=--server.port=9090 --spring.data.mongodb.uri=mongodb://localhost:27017/autre_base"
```

---

## 🧰 IDE (IntelliJ IDEA)

1. *Open* → sélectionner le `pom.xml`.
2. *Project Structure* → SDK **21**.
3. Installer le plugin **Lombok** et activer *Annotation Processing* (*Settings → Build → Compiler → Annotation Processors*).
4. Lancer `ArchitectureApplication`.

---

## 🩺 Résolution de problèmes

| Symptôme | Cause probable | Solution |
|---|---|---|
| `MongoTimeoutException` / `Connection refused` à la première requête | MongoDB non démarré | étape 1 ; l'application **démarre quand même** (connexion paresseuse) |
| `Port 8080 was already in use` | autre processus | l'arrêter, ou `--server.port=9090` |
| `cannot find symbol` sur des getters / `builder()` | Lombok non actif dans l'IDE | plugin Lombok + annotation processing |
| `invalid target release: 21` | JDK < 21 | installer un JDK 21 (`JAVA_HOME`) |
| `Could not find a valid Docker environment` | Docker Desktop arrêté | le démarrer (seul le test d'intégration en a besoin) |
| `mongod` introuvable | pas dans le `PATH` | ajouter `C:\Program Files\MongoDB\Server\<version>\bin` au `PATH` |

---

[[Home]] | ← [[Exercices]] | [[Architecture]] →
