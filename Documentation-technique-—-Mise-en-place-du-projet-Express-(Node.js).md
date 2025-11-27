###  Objectif

Création d’un projet **Node.js + Express** à l’aide d’`express-generator`, migration vers **Pug** (anciennement Jade), et sécurisation des dépendances.

### 1. Vérification des versions Node.js et npm

```
npx -vnpm -vnode -v
```

**Résultats :**
```
npx : 11.6.2 npm : 11.6.2 node : v22.18.0 
```
➡️ Versions récentes et compatibles avec Express 4.21.x.

**Source :**
- Node.js LTS versions
- npm CLI documentation

### 2. Création du squelette du projet avec Express Generator

```
npx express-generator
```

**Sortie console :**
```
Need to install the following packages:express-generator@4.16.1Ok to proceed? (y) y
```

- L’outil a créé la structure standard du projet :

Le message d’avertissement indiquait que **Jade** (ancien moteur de vues) est obsolète.

**Source :**
- [Express Generator - Documentation officielle](https://expressjs.com/en/starter/generator.html "https://expressjs.com/en/starter/generator.html")

###  3. Installation des dépendances du projet
```
npm install
```
**Résultats :**
```
added 99 packages, and audited 100 packages in 7s 14 vulnerabilities (6 low, 5 high, 3 critical)
```

Dépendances installées mais avec vulnérabilités liées à Jade et Express (anciennes versions).

**Source :**
- [npm install documentation](https://docs.npmjs.com/cli/v11/commands/npm-install "https://docs.npmjs.com/cli/v11/commands/npm-install")

### 4. Suppression du moteur de vue Jade et remplacement par Pug
**Désinstallation :**

```
npm uninstall jade
```
**Installation :**
```
npm install pug
```
**Résultats :**
```
removed 46 packages, and audited 54 packages in 2sadded 51 packages, and audited 105 packages in 3s 
```

### 4.1 Mise à jour dans `app.js` :

Avant :
```
app.set('view engine', 'jade');
```

Après :
```
app.set('view engine', 'pug');
```

**Renommage des fichiers :**

Les fichiers `.jade` ont été renommés manuellement en `.pug` :
```
error.jade → error.pugindex.jade → index.puglayout.jade → layout.pug
```

**Sources :**
- [Migration Jade → Pug (site officiel)](https://pugjs.org/api/migration-v2.html "https://pugjs.org/api/migration-v2.html")
- [Express.js View Engines](https://expressjs.com/en/guide/using-template-engines.html "https://expressjs.com/en/guide/using-template-engines.html")

### 5. Correction des vulnérabilités

**Audit initial :**
```
npm audit
```

**Correctif automatique :**
```
npm audit fix
```

**Mise à jour forcée (Express + Morgan) :**
```
npm audit fix --force
```

**Résultats :**
```
added 36 packages, changed 18 packages, and audited 141 packages in 3sfound 0 vulnerabilities
```

Express a été mis à jour vers **v4.21.2**, corrigeant toutes les failles signalées.

**Source :**
- [npm audit documentation](https://docs.npmjs.com/cli/v11/commands/npm-audit "https://docs.npmjs.com/cli/v11/commands/npm-audit")

### 6. Mise à jour d’Express Generator

```
npm install -g express-generator
```

**Résultats :**
```
added 10 packages in 3s 
```

Permet d’avoir les dernières options et le support Pug lors de futures générations.

**Source :**
- [express-generator on npm](https://www.npmjs.com/package/express-generator "https://www.npmjs.com/package/express-generator")

### 7. Lancement de l’application

```
npm start
```

**Sortie console :**
```
> i321-alex-alexandre-distributed-systems@0.0.0 start > node ./bin/www 
```

**Vérification :**

Ouvrir dans le navigateur :  
👉 [http://localhost:3000](http://localhost:3000/ "http://localhost:3000/")

La page d’accueil s’affiche correctement avec le moteur Pug.

**Source :**

- Express Application Structure Guide

```
public/routes/views/bin/app.jspackage.json
```

Express application generator

Learn how to use the Express application generator tool to quickly create a skeleton for your Express.js applications, streamlining setup and configuration.

### 6. Ajout du support des variables d’environnement

### 6.1 Création du fichier `.gitignore`

Afin d’éviter de commettre des fichiers inutiles ou sensibles, on ajoute deux lignes au `.gitignore` :
```
echo "node_modules/" >> .gitignoreecho ".env" >> .gitignore
```

**Résultat :**  
Le fichier `.gitignore` contient maintenant :
```
node_modules/.env 
```

Ces fichiers ne seront plus suivis par Git, ce qui protège les informations sensibles et allège le dépôt.

### 6.2 Installation de `dotenv`
```
npm install dotenv
```

**Résultat :**
```
added 1 package, and audited 142 packages in 1s20 packages are looking for fundingrun `npm fund` for detailsfound 0 vulnerabilities
```

**Source :** [npmjs.com/package/dotenv](https://www.npmjs.com/package/dotenv "https://www.npmjs.com/package/dotenv")

### 6.3 Configuration dans `app.js`

Le module `dotenv` est chargé tout en haut du fichier `app.js`, avant toute autre initialisation :
```
require('dotenv').config();
```

### 6.4 Création du fichier `.env`
À la racine du projet (`C:\Users\ps78ppi\WebstormProjects\I321_Alex_Alexandre_distributed_systems\`), création du fichier `.env` :

```
New-Item .env 
```

Puis ajout des variables nécessaires, par exemple :

```
PORT=3000 NODE_ENV=development
```

> **Astuce :**  
> WebStorm peut proposer d’installer un **plugin** `**.env file support**`.  
> Il est recommandé de l’installer : il ajoute la coloration syntaxique, la validation et l’autocomplétion pour `process.env`.

### 7. Démarrage du serveur et gestion des ports

### 7.1 Lancement du projet
```
npm start
```

**Résultat obtenu :**
```
[dotenv@17.2.3] injecting env (3) from .env -- tip: ⚙️  enable debug logging with { debug: true }Application I321_Alex_Alexandre_distributed_systems démarrée sur le port 3000Port 3000 is already in use
```

L’application démarre bien, mais le port `3000` est déjà utilisé.

### 7.2 Résolution du conflit de port

**Libérer le port**

Lister le processus utilisant le port 3000 :
```
netstat -ano | findstr :3000
```

Puis tuer le processus identifié :
```
taskkill /PID <PID> /F
```

## Tableau récapitulatif des versions

|**Élément**|**Version / État**|
|---|---|
|**Node.js**|v22.18.0|
|**npm**|11.6.2|
|**express**|4.21.2 ✅ (mise à jour via `npm audit fix --force`)|
|**pug**|3.0.3 ✅ (migration complète depuis Jade)|
|**morgan**|1.10.1 ✅ (dernière version stable)|
|**dotenv**|17.2.3 ✅ (chargement automatique des variables d’environnement)|
|**vulnérabilités**|0 🔒|
|**moteur de vue**|Pug ✅|
|**audit npm**|✅ propre|
|**.gitignore**|✅ contient `node_modules/` et `.env`|
|**fichier** `**.env**`|✅ créé à la racine du projet|
|**plugin** `**.env**` **WebStorm**|💡 recommandé (non obligatoire)|
|`**app.js**`|✅ mis à jour pour charger `dotenv` et utiliser `pug`|
|`**bin/www**`|⚠️ à adapter pour utiliser `process.env.PORT` (optionnel)|