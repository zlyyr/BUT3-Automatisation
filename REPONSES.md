# Partie B — Sous le capot

## 1. Couches et cache

Chaque instruction du Dockerfile produit une couche. Docker réutilise une couche tant que l'instruction **et tout ce qui la précède** n'ont pas changé ; dès qu'une couche change, toutes les suivantes sont reconstruites.

**Instructions qui changent rarement (donc en cache) :**
- `FROM node:24-alpine` : l'image de base ne change que si on change de version.
- `WORKDIR /app` : fixe.
- `COPY package*.json ./` : ne change que si on ajoute, retire ou met à jour une dépendance.
- `RUN npm ci` / `RUN npm ci --omit=dev` : reste en cache tant que `package*.json` n'a pas bougé. C'est l'étape la plus longue, donc celle qu'on veut absolument garder en cache.

**Instructions qui changent à chaque commit :**
- `COPY . .` : le code source change à chaque commit.
- `RUN npm run build` : dépend du code copié juste avant, donc il est refait.
- Dans l'étape finale, `COPY --from=build /app/dist ./dist` : le code compilé change.
- `ARG GIT_SHA` / `ENV GIT_SHA=...` : le sha est différent à chaque commit. C'est pour cela qu'ils sont placés **à la fin**, après `npm ci`, pour ne pas invalider le cache des dépendances.

**Pourquoi `COPY package*.json` avant `COPY . .` ?**
Pour séparer « les dépendances » de « le code ». Si on copiait tout le projet d'un coup avant `npm ci`, la moindre modification (même une ligne du README) invaliderait la couche de copie, et donc `npm ci` serait relancé à chaque build. En copiant d'abord uniquement `package.json` et `package-lock.json`, `npm ci` ne se relance que lorsque les dépendances changent réellement. Je l'ai vérifié avec le test du cache : après modification du README, `npm ci` est marqué `CACHED`.

## 2. `.dockerignore`

Le `.dockerignore` filtre ce qui est envoyé à Docker comme **contexte de build**. Sans lui, tout le dossier du projet serait envoyé, et `COPY . .` copierait tout dans l'image :

- **`.env`** : les secrets locaux (mot de passe de la base, tokens) se retrouveraient dans l'image. Comme l'image est publique sur GHCR, n'importe qui pourrait la télécharger et lire ces secrets.
- **`node_modules`** : le dossier local (s'il existe) écraserait celui installé par `npm ci`. Il est lourd, et il peut contenir des binaires compilés pour macOS/ARM qui ne fonctionnent pas sous Linux dans le conteneur.
- **`dist`** : un ancien build local pourrait se mélanger avec celui produit dans le conteneur ; on veut que `dist/` soit toujours régénéré par `npm run build`.
- **`.git`** : tout l'historique du dépôt, inutile pour faire tourner l'appli, potentiellement lourd et pouvant contenir d'anciens fichiers sensibles.
- **`coverage`**, logs, etc. : fichiers inutiles qui alourdissent l'image.

Conséquences : image plus lourde, build plus lent (gros contexte à envoyer), cache invalidé plus souvent (n'importe quel fichier modifié dans `.git` change la couche `COPY . .`), et surtout risque de fuite de secrets.

## 3. Image vs conteneur

- Une **image** est un modèle **figé, en lecture seule** : le système de fichiers (Node, dépendances, `dist/`) et la configuration de démarrage (`CMD`, `ENV`, `USER`…). On la construit avec `docker build`, on la publie avec `docker push`. C'est l'équivalent d'une classe, ou d'un programme sur le disque.
- Un **conteneur** est une **instance en cours d'exécution** d'une image, avec une couche inscriptible par-dessus, ses propres processus, son réseau et son nom. On le crée avec `docker run`. C'est l'équivalent d'un objet, ou d'un processus. On peut lancer plusieurs conteneurs à partir de la même image.

**Que devient un conteneur arrêté ?** Il n'est plus en mémoire, mais il existe toujours sur le disque avec sa couche inscriptible (visible avec `docker ps -a`), et on peut le relancer avec `docker start`. Il faut le supprimer avec `docker rm` pour qu'il disparaisse. Dans cet exercice, on lance les conteneurs avec `--rm` : ils sont **supprimés automatiquement** à l'arrêt, et toutes les données écrites dedans sont perdues (c'est pourquoi la base `db` repart de zéro à chaque relance, faute de volume). L'image, elle, n'est pas touchée.

## 4. `npm ci` vs `npm install`

- `package.json` déclare des **plages de versions** (ex. `^4.18.0` = « n'importe quelle 4.x à partir de 4.18.0 »). Deux `npm install` à deux dates différentes peuvent donc installer des versions différentes, y compris pour les dépendances indirectes.
- `package-lock.json` fige la **version exacte** de **chaque** paquet de l'arbre complet (dépendances directes et indirectes), avec un hash d'intégrité. Il garantit que tout le monde (ma machine, le build Docker, la CI) installe exactement les mêmes fichiers.

`npm ci` est fait pour les environnements automatisés :
- il installe **strictement** ce qui est dans `package-lock.json`, sans jamais le modifier ;
- il **échoue** si `package.json` et `package-lock.json` ne sont pas cohérents, au lieu de « corriger » silencieusement ;
- il supprime `node_modules` avant d'installer, donc il part toujours d'un état propre ;
- il est généralement plus rapide que `npm install`.

Résultat : un build **reproductible**. La même image aujourd'hui et dans six mois. `npm install`, lui, peut mettre à jour le lock et installer des versions différentes.

Dans l'étape finale, `npm ci --omit=dev` n'installe que les dépendances de production : TypeScript, les outils de test, etc. ne servent qu'à compiler, ils n'ont rien à faire dans l'image qui tourne en production.

## 5. La taille

Une image de 400 Mo pose plusieurs problèmes :

- **Push plus long** : chaque `docker push` vers GHCR envoie les couches modifiées ; plus l'image est grosse, plus c'est long (et plus ça consomme de bande passante et de stockage sur le registre).
- **Déploiement plus lent** : Render doit **télécharger** l'image avant de démarrer le service. 400 Mo à tirer, c'est un démarrage plus lent, donc une mise en production plus lente et un rollback plus lent en cas de problème. Sur l'offre gratuite, où l'instance s'endort et redémarre, ça compte aussi.
- **Surface d'attaque plus grande** : chaque paquet présent dans l'image (compilateur TypeScript, outils de dev, outils de build…) est une faille potentielle, même s'il ne sert à rien en production.
- **Coût** : stockage et transfert facturés à grande échelle, et sur plusieurs serveurs ça se multiplie.

C'est l'intérêt du multi-étapes : l'étape `build` contient tout ce qu'il faut pour compiler, mais l'image finale ne garde que Node, les dépendances de production et `dist/`. Avec Alpine comme base, l'image passe à environ 150-200 Mo.

## 6. `localhost`

`localhost` signifie toujours « **la machine sur laquelle je tourne** ».

- **En local** (appli lancée directement sur le Mac), `localhost` = le Mac. Postgres y est joignable grâce au port publié (`-p 5432:5432`), donc `localhost:5432` fonctionne.
- **Dans le conteneur**, chaque conteneur a sa propre pile réseau : `localhost` désigne **le conteneur de l'appli lui-même**. Aucun Postgres n'y écoute sur le port 5432, d'où l'erreur `ECONNREFUSED`.

**Ce qu'il faut à la place** : mettre les deux conteneurs sur le même réseau Docker (`excuses-net`) et utiliser le **nom du conteneur** comme hôte : `postgres://postgres:<mdp>@db:5432/excuses`. Le DNS interne de Docker résout `db` vers l'adresse IP du conteneur Postgres. Sur Render, c'est la même logique : on utilise l'adresse de Neon fournie dans `DATABASE_URL`, jamais `localhost`.

---

### Remarque : architecture de l'image

En déployant sur Render, j'ai eu l'erreur « Images must be built with the platform linux/amd64 ». Mon Mac a une puce Apple (ARM), donc `docker build` produit par défaut une image `linux/arm64`. Les serveurs de Render sont en `amd64` : il faut construire avec `docker build --platform linux/amd64 ...`. Une image est construite pour une architecture précise, qui doit correspondre à celle du serveur.
