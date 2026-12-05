# TP5 — Réponses

**Nom Prénom :** ALLANI Mohamed Yessine

> Répondez sous chaque question. Si vous avez utilisé `scripts/rattrapage.sh`, indiquez ici pour quelle(s) partie(s) : **aucune**, le script de rattrapage n'a pas été utilisé.

## Partie 1 — Intégration continue

**Q1.** Mettez en correspondance le job Jenkins `site-cours-ci` de la séance 6 et `ci.yml` : qu'est-ce qui remplace *Provide Node & npm*, l'étape shell, la publication JUnit ? Qui fournit la machine qui exécute le job ?

- *Provide Node & npm* (`node-22`) est remplacé par l'action `actions/setup-node@v7` avec `node-version: 22`.
- Le bloc *Gestion du code source* est remplacé par `actions/checkout@v7`.
- L'étape *Exécuter un script shell* est remplacée par les étapes `run:` (`npm ci`, `npm run lint`, `npm run test:unit`), lancées dans `frontend/` grâce à `defaults.run.working-directory`.
- La publication JUnit n'a pas besoin d'une étape dédiée : GitHub affiche directement le résultat dans le résumé du run, avec des **annotations** sur les tests en échec (on l'a vu sur le run rouge : « trie les cours par numéro de séance »), et le rapport Vitest dans le *summary*.
- La machine est fournie par **GitHub** : un *runner* `ubuntu-latest` neuf, créé pour chaque job et détruit ensuite. Avec Jenkins, c'était notre propre agent à installer et maintenir.

**Q2.** À quoi sert `cache: npm` ? Pourquoi `npm ci` et pas `npm install` en intégration continue ?

- `cache: npm` garde le cache des paquets npm d'un run à l'autre (la clé dépend de `frontend/package-lock.json`). Les runs suivants n'ont pas à tout retélécharger, donc la CI est plus rapide : `npm ci` est passé de 54 s au premier run à environ 14 s ensuite.
- `npm ci` installe **exactement** les versions écrites dans `package-lock.json`, part d'un `node_modules` vide, ne modifie jamais le lockfile et échoue si `package.json` et le lockfile ne correspondent pas. Le build est donc **reproductible** : on teste ce qui sera livré. `npm install` peut résoudre des versions plus récentes et réécrire le lockfile, ce qui donnerait des résultats différents d'une machine à l'autre.

**Q3.** Le run rouge est apparu *après* le push. Que faudrait-il configurer sur GitHub pour qu'un code rouge ne puisse jamais arriver sur `main` ?

Il faut une **règle de protection de branche** (ou un *ruleset*) sur `main` : *Settings → Branches / Rules* :
- interdire le push direct sur `main` et **imposer une pull request** ;
- rendre le check **« CI / tests » obligatoire** (*Require status checks to pass before merging*) ;
- éventuellement exiger que la branche soit à jour et une revue de code.

Ainsi, le workflow tourne sur la pull request (`on: pull_request`) et le bouton *Merge* reste bloqué tant que la CI est rouge. (Dans ce TP, on ne protège pas `main`, car le bot de la partie 4 doit pouvoir y pousser.)

## Partie 2 — Kubernetes

**Q4.** Deployment ou Service : lequel crée les pods, lequel leur donne une adresse ? Pourquoi le front joint-il `http://strapi:1337` et pas l'IP d'un pod ?

- Le **Deployment** crée les pods (via un ReplicaSet) et maintient le nombre demandé (`replicas`).
- Le **Service** leur donne une **adresse stable** (une IP virtuelle et un nom DNS) et répartit le trafic entre les pods qui portent le bon label (`selector: app: strapi`).
- Les pods sont éphémères : à chaque redémarrage ou remplacement, un pod reçoit une **nouvelle IP**. Le front utilise donc le nom du Service, `strapi`, résolu par le DNS du cluster, comme le nom de service dans Docker Compose. Cette adresse ne change jamais, quel que soit le pod derrière.

**Q5.** Qu'avez-vous observé au démarrage de Strapi, sans `depends_on` ? Pourquoi cela finit-il par fonctionner ? À quoi sert la `readinessProbe` ?

- Le pod Strapi a **redémarré 2 fois** (colonne `RESTARTS = 2`) : il a démarré avant que PostgreSQL soit prêt, n'a pas pu se connecter à la base et s'est arrêté en erreur.
- Kubernetes **relance automatiquement** un conteneur qui échoue, avec un délai croissant (*CrashLoopBackOff*). Dès que PostgreSQL a répondu, la tentative suivante a réussi et le pod est resté en `1/1 Running`. Il n'y a pas d'ordre de démarrage : le système converge tout seul.
- La `readinessProbe` (ici `GET /_health`) indique quand le pod est **prêt à recevoir du trafic**. Tant qu'elle échoue, le pod reste en `0/1` et le Service ne lui envoie aucune requête. On l'a vu sur les nouveaux pods du front, restés quelques secondes en `0/1 Running` avant de passer à `1/1`.

**Q6.** Après `kubectl delete pod` sur un pod du front, puis sur `postgres-0`, que s'est-il passé ? Pourquoi les cours ont-ils survécu ?

- **Pod du front** : `front-64f979555c-47252` a été supprimé, et un nouveau pod `front-64f979555c-gr97f` (nouveau nom aléatoire) est apparu quelques secondes plus tard. Le Deployment demande 2 répliques, donc il en recrée une immédiatement. Le site est resté disponible grâce au 2ᵉ pod.
- **`postgres-0`** : il a été recréé **avec le même nom** `postgres-0`, car un StatefulSet donne une identité stable à ses pods.
- Les cours ont survécu parce que les données de PostgreSQL ne sont pas dans le conteneur mais sur un **volume persistant** : le PersistentVolumeClaim `pgdata-postgres-0`. Ce PVC n'est pas supprimé avec le pod, et le nouveau `postgres-0` est rebranché sur le même volume. Après son retour, le site affichait toujours les 6 cours.

**Q7.** Le Secret est-il chiffré (`kubectl -n cours get secret cours-secrets -o yaml`) ? Quel est le risque d'un Secret commité dans un dépôt public ? Citez une solution.

- **Non.** Les valeurs sont seulement encodées en **base64**, ce qui n'est pas un chiffrement : `echo <valeur> | base64 -d` redonne le mot de passe en clair.
- Commité dans un dépôt public, le Secret est **lisible par tout le monde**, et pour toujours (il reste dans l'historique Git même si on le supprime ensuite). N'importe qui peut récupérer les mots de passe de la base et de Strapi.
- Solutions possibles : **Sealed Secrets** (on commite un secret chiffré que seul le contrôleur du cluster peut déchiffrer), **SOPS** (fichiers chiffrés, supporté par Argo CD via un plugin), ou **External Secrets Operator** (le secret reste dans un coffre comme Vault ou un gestionnaire de secrets cloud, et Git ne contient qu'une référence).

## Partie 3 — GitOps

**Q8.** Push ou pull : qui applique les manifests sur le cluster ? Pourquoi la CI n'a-t-elle besoin d'aucun accès au cluster, ni votre poste d'aucune connexion entrante ?

- C'est un modèle **pull** : c'est **Argo CD, installé dans le cluster**, qui lit le dépôt Git (dossier `k8s/`, branche `main`) et applique les manifests. En séance 6, au contraire, Jenkins *poussait* vers la VM avec Ansible.
- La CI ne fait qu'écrire dans Git (et publier l'image sur GHCR). Elle n'a donc besoin d'**aucun identifiant ni accès réseau vers le cluster**, ce qui réduit fortement la surface d'attaque.
- Toutes les connexions partent **du cluster vers l'extérieur** (Argo CD vers GitHub, minikube vers ghcr.io). Personne n'a besoin de joindre le poste ou le cluster de l'extérieur : aucun port à ouvrir, ce qui marche même derrière un NAT ou un pare-feu.

**Q9.** Après `kubectl scale … --replicas=3`, que s'est-il passé ? Dans quel cas `selfHeal` est-il précieux, dans quel cas est-il gênant ?

- Un 3ᵉ pod `front-64f979555c-l2cpb` a été créé, puis il est passé en `Terminating` **au bout d'environ 5 secondes** : Argo CD a détecté l'écart avec Git (`replicas: 2`) et l'a corrigé (capture `argocd-selfheal.png`). Quand on a ensuite mis `replicas: 3` **dans Git**, Argo CD a créé le 3ᵉ pod et l'a gardé.
- **Précieux** : il empêche la dérive de configuration. Une modification manuelle, une erreur ou une action malveillante sur le cluster est annulée, et le cluster reste exactement conforme à Git, la seule source de vérité auditée.
- **Gênant** : en cas d'urgence (incident en production, pic de charge où l'on veut scaler à la main, débogage en direct), toute correction manuelle est aussitôt annulée. Il faut passer par un commit, ou désactiver temporairement l'auto-sync. Il entre aussi en conflit avec les outils qui modifient le cluster eux-mêmes, comme un HorizontalPodAutoscaler qui change `replicas` (il faut alors ignorer ce champ avec `ignoreDifferences`).

**Q10.** Pourquoi a-t-on réglé l'intervalle de lecture de Git à 30 s ? Comment Argo CD serait-il prévenu d'un commit en entreprise ?

- Par défaut, Argo CD relit Git toutes les **3 minutes**. Notre cluster minikube est sur notre poste : GitHub ne peut pas le joindre pour le prévenir d'un commit. On a donc raccourci le *polling* à 30 s (`timeout.reconciliation`) pour voir les changements rapidement pendant le TP.
- En entreprise, on configure un **webhook** : à chaque push, GitHub (ou GitLab…) envoie une requête HTTP à l'API d'Argo CD (`/api/webhook`), qui rafraîchit l'application immédiatement. Le polling reste en filet de sécurité.

## Partie 4 — Release de bout en bout

**Q11.** Après le push du nouveau titre sans tag, pourquoi le site n'a-t-il pas changé ? Distinguez intégration continue, livraison continue et déploiement continu.

- Le push a seulement déclenché `ci.yml` (lint et tests, en vert). **Aucune image** n'a été construite avec le nouveau code, et `k8s/kustomization.yaml` pointait toujours vers `ghcr.io/wissemwis/devops2-tp5-front:0.2.0`. Argo CD n'avait donc rien à changer : le cluster suit Git, et Git ne demandait pas de nouvelle image.
- **Intégration continue** : chaque push est automatiquement construit et testé, pour détecter les erreurs au plus tôt.
- **Livraison continue** : chaque version validée est automatiquement transformée en artefact prêt à déployer (image versionnée publiée sur un registre). La mise en production reste une décision : ici, poser un tag.
- **Déploiement continu** : chaque changement validé part en production sans intervention humaine. Ici, une fois le tag posé, la suite est entièrement automatique (le bot écrit la version, Argo CD déploie).

**Q12.** Décrivez la chaîne qui va du tag `v0.3.0` aux nouveaux pods en citant chaque job et qui fait quoi. Pourquoi le commit du bot ne relance-t-il aucun workflow ?

1. `git push origin v0.3.0` : le tag correspond à `v*.*.*` et déclenche `release.yml`.
2. Job **`ci`** : réutilise `ci.yml` (grâce à `workflow_call`), avec lint et tests unitaires (27 s).
3. Job **`image`** (`needs: ci`, permission `packages: write`) : calcule le nom `ghcr.io/yessineallani/cours-front:0.3.0` (compte en minuscules, `v` retiré), se connecte à GHCR avec le `GITHUB_TOKEN`, puis construit la cible `runner` de `frontend/Dockerfile` et la pousse (1 min 18 s).
4. Job **`livrer`** (`needs: image`, permission `contents: write`) : `kustomize edit set image` réécrit `k8s/kustomization.yaml`, puis `github-actions[bot]` commite « Livre ghcr.io/yessineallani/cours-front:0.3.0 » (commit `bc04334`) et pousse sur `main`.
5. **Argo CD** (dans le cluster) voit le nouveau commit en moins de 30 s, applique le Deployment `front` modifié, et Kubernetes fait un **rolling update** : les pods sont remplacés un par un par ceux de la nouvelle image (`front-c7dc7f4b7-…`), sans coupure.

La CI ne touche jamais au cluster. Le commit du bot ne relance aucun workflow parce qu'il est poussé avec le **`GITHUB_TOKEN`** : GitHub ne déclenche aucun nouveau workflow pour un événement créé avec ce jeton, ce qui évite les boucles infinies (commit → workflow → commit…). De plus, `release.yml` ne réagit qu'aux tags, pas aux pushes sur `main`.

**Q13.** `v0.3.1` : quel job a échoué, lesquels ont été ignorés ? Pourquoi le cluster n'a-t-il pas bougé ?

- Le job **`ci / tests`** a échoué (le test « trie les cours par numéro de séance » est rouge, car le tri est inversé).
- Les jobs **`image`** et **`livrer`** ont été **ignorés** (*skipped*), à cause de la chaîne `needs` : `image` attend que `ci` réussisse, et `livrer` attend `image` (capture `release-bloquee.png`).
- Aucune image `0.3.1` n'a été construite et aucun commit n'a modifié `k8s/`. Git demandait toujours la `0.3.0`, donc Argo CD n'avait rien à appliquer : le cluster est resté en `ghcr.io/yessineallani/cours-front:0.3.0`. Un test rouge bloque toute la livraison.

**Q14.** Rollback par `git revert` ou par le bouton *Rollback* d'Argo CD : pourquoi Git ? Que montre `git log --oneline k8s/kustomization.yaml` ?

- En GitOps, **Git est la seule source de vérité**. Le bouton *Rollback* redéploie une ancienne version sans modifier Git : le cluster ne correspond plus à Git, et avec l'auto-sync et le selfHeal, Argo CD le refuse ou le défait aussitôt. Avec `git revert`, le retour en arrière est un commit comme un autre : **tracé** (qui, quand, pourquoi), **revu**, **réversible**, et appliqué automatiquement par Argo CD. Le cluster et Git restent cohérents.
- `git log --oneline k8s/kustomization.yaml` montre **l'historique des versions déployées** :
  ```
  bc04334 Livre ghcr.io/yessineallani/cours-front:0.3.0
  c4a29f8 Déploie le front sur Kubernetes
  309d1e5 TP5 — CI/CD, GitOps et Kubernetes : dépôt de départ
  ```
  On y retrouve le commit du bot à annuler. Après `git revert --no-edit bc04334` (commit `16a0073`) et un push, Argo CD a redéployé `ghcr.io/wissemwis/devops2-tp5-front:0.2.0`, et le site a retrouvé son ancien titre.

**Q15.** Pourquoi `ImagePullBackOff` quand le package est privé ? Comment déployer depuis un registre privé ?

- Le kubelet de minikube télécharge les images **sans identifiants** (en anonyme). Pour un package privé, ghcr.io refuse le téléchargement (401/403), le pod ne peut pas démarrer, et Kubernetes réessaie avec un délai croissant : `ErrImagePull`, puis `ImagePullBackOff`. `kubectl describe pod` montre l'erreur d'authentification.
- Pour un registre privé, on crée un Secret de type `docker-registry` contenant un jeton en lecture seule (un *Personal Access Token* avec `read:packages`) :
  ```bash
  kubectl -n cours create secret docker-registry ghcr-pull \
    --docker-server=ghcr.io --docker-username=<compte> --docker-password=<jeton>
  ```
  puis on le référence dans le pod (`spec.imagePullSecrets: [{name: ghcr-pull}]`) ou dans le ServiceAccount du namespace. En GitOps, ce secret doit lui-même être géré de façon sûre (Sealed Secrets, External Secrets…), jamais en clair dans Git.

## Partie 5 — Synthèse

**Q16.** Comparez la séance 6 et ce TP (Jenkins / GitHub Actions, Ansible / Argo CD, Compose / Kubernetes, Nexus / GHCR) : un avantage de chaque côté. Kustomize ou Helm : lequel pour votre application, lequel pour installer Argo CD, et pourquoi ?

| Séance 6 | TP5 | Avantage séance 6 | Avantage TP5 |
|---|---|---|---|
| Jenkins | GitHub Actions | Auto-hébergé : contrôle total, énormément de plugins, aucune dépendance à GitHub, pas de limite de minutes | Rien à installer ni maintenir, runners neufs à chaque job, workflow versionné dans le dépôt avec le code |
| Ansible | Argo CD | Généraliste : configure aussi l'OS, les paquets, des machines hors Kubernetes | Modèle pull : réconciliation continue, correction automatique de la dérive (selfHeal), aucun accès au cluster à donner à la CI, rollback par Git |
| Docker Compose | Kubernetes | Très simple, léger, idéal en développement ou sur une seule machine | Auto-réparation (pods recréés), plusieurs répliques, rolling updates sans coupure, scalabilité sur plusieurs nœuds |
| Nexus | GHCR | Auto-hébergé, multi-formats (npm, Maven, Docker…), données gardées en interne | Intégré à GitHub : authentification par `GITHUB_TOKEN`, aucun serveur à maintenir, package lié au dépôt |

- **Kustomize pour notre application** : nos manifests sont simples et nous appartiennent. Kustomize les garde en YAML lisible, sans templates, et une seule ligne (`images:`) suffit à changer la version, ce que fait `kustomize edit set image` dans la CI. Il est intégré à `kubectl` et compris nativement par Argo CD.
- **Helm pour installer Argo CD** : c'est un logiciel tiers, complexe (des dizaines d'objets, des CRD). Son chart officiel est paramétrable par un `values.yaml` (réplicas, ingress, config, ici le `timeout.reconciliation`) et gère versions, mises à jour et désinstallation. On réutilise le paquet de l'éditeur au lieu de maintenir ses manifests. (Dans le TP, le script applique le manifest `install.yaml` épinglé en v3.6.3 puis le patche, ce qui marche pour un usage simple.)

**Q17.** Les tests E2E Playwright ne font pas partie de la chaîne. Où les placeriez-vous dans une chaîne GitOps ?

Les tests E2E ont besoin de l'application **complète en fonctionnement** (front, Strapi, PostgreSQL). Je les placerais à deux endroits :

1. **Dans la CI, avant la livraison** : un job `e2e` dans `release.yml`, entre `image` et `livrer` (`needs: image`). Il démarre la stack avec l'image qu'on vient de construire (Docker Compose ou un cluster *kind* éphémère sur le runner), puis lance Playwright. Le job `livrer` aurait alors `needs: [image, e2e]` : un E2E rouge bloque la livraison, comme le test unitaire pour `v0.3.1`.
2. **Après le déploiement sur un environnement de préproduction** : en GitOps, on aurait deux dossiers (`k8s/overlays/staging` et `k8s/overlays/prod`). Le bot livre d'abord en staging, Argo CD déploie, puis un job (ou un *PostSync hook* d'Argo CD) lance Playwright contre l'URL de staging. Si c'est vert, la CI ouvre une pull request (ou fait le commit) qui promeut la même version en production.

On garde ainsi les tests rapides (lint, unitaires) au début, et les tests lents et coûteux juste avant la production.
