# TP5 — Réponses

**Nom Prénom :**

> Répondez sous chaque question. Si vous avez utilisé `scripts/rattrapage.sh`, indiquez ici pour quelle(s) partie(s) :


## Partie 1 — Intégration continue

**Q1.** Mettez en correspondance le job Jenkins `site-cours-ci` de la séance 6 et `ci.yml` : qu'est-ce qui remplace *Provide Node & npm*, l'étape shell, la publication JUnit ? Qui fournit la machine qui exécute le job ?

- *Provide Node & npm* → `actions/setup-node@v7` (Node 22).
- Étape shell → `run: npm ci`, `npm run lint`, `npm run test:unit`.
- Publication JUnit → le résumé du run (Vitest Test Report) et les annotations sur le test en échec.
- La machine (runner `ubuntu-latest`) est fournie par GitHub. Avec Jenkins, c'était un agent que l'on gérait soi-même.

**Q2.** À quoi sert `cache: npm` ? Pourquoi `npm ci` et pas `npm install` en intégration continue ?

- `cache: npm` garde les paquets téléchargés d'un run à l'autre, donc les runs sont plus rapides.
- `npm ci` installe exactement les versions du `package-lock.json`, sur une installation propre, et échoue si le lock ne correspond pas au `package.json`. Le résultat est reproductible. `npm install` peut modifier le lock et changer des versions.

**Q3.** Le run rouge est apparu *après* le push. Que faudrait-il configurer sur GitHub pour qu'un code rouge ne puisse jamais arriver sur `main` ?

Une règle de protection de branche sur `main` (*branch protection rule* ou *ruleset*) :
- interdire le push direct ;
- exiger une pull request ;
- exiger que le check CI `tests` soit vert avant de pouvoir fusionner.

## Partie 2 — Kubernetes

**Q4.** Deployment ou Service : lequel crée les pods, lequel leur donne une adresse ? Pourquoi le front joint-il `http://strapi:1337` et pas l'IP d'un pod ?

- Le Deployment crée et maintient les pods. Le Service leur donne une adresse stable (nom DNS).
- Les pods sont éphémères : leur IP change à chaque recréation. Le nom `strapi` est résolu par le DNS du cluster vers le Service, qui redirige vers les pods disponibles.

**Q5.** Qu'avez-vous observé au démarrage de Strapi, sans `depends_on` ? Pourquoi cela finit-il par fonctionner ? À quoi sert la `readinessProbe` ?

- Strapi est passé par `Error` puis `CrashLoopBackOff` (2 redémarrages), car PostgreSQL n'était pas encore prêt.
- Kubernetes redémarre automatiquement le pod en échec, jusqu'à ce que Postgres réponde. Strapi est alors passé `1/1 Running`.
- La `readinessProbe` indique si le pod est prêt : tant qu'elle échoue, le pod ne reçoit aucun trafic.

**Q6.** Après `kubectl delete pod` sur un pod du front, puis sur `postgres-0`, que s'est-il passé ? Pourquoi les cours ont-ils survécu ?

- Le Deployment a recréé immédiatement un pod du front (nouveau nom). Le StatefulSet a recréé `postgres-0` avec le même nom.
- Les données sont dans le volume persistant (PVC `pgdata-postgres-0`), pas dans le pod. Le nouveau pod se rattache au même volume, donc les 6 cours sont toujours là.

**Q7.** Le Secret est-il chiffré (`kubectl -n cours get secret cours-secrets -o yaml`) ? Quel est le risque d'un Secret commité dans un dépôt public ? Citez une solution.

- Non : les valeurs sont seulement encodées en base64, ce qui se décode en une commande.
- Dans un dépôt public, n'importe qui peut lire les mots de passe.
- Solutions : Sealed Secrets, SOPS, External Secrets ou Vault.

## Partie 3 — GitOps

**Q8.** Push ou pull : qui applique les manifests sur le cluster ? Pourquoi la CI n'a-t-elle besoin d'aucun accès au cluster, ni votre poste d'aucune connexion entrante ?

- Modèle **pull** : Argo CD, installé dans le cluster, lit Git et applique.
- La CI ne fait que construire l'image et écrire dans Git, donc elle n'a pas d'identifiants du cluster. Le cluster ne fait que des connexions sortantes vers GitHub, donc aucun port entrant n'est à ouvrir.

**Q9.** Après `kubectl scale … --replicas=3`, que s'est-il passé ? Dans quel cas `selfHeal` est-il précieux, dans quel cas est-il gênant ?

- Un 3e pod est apparu, puis Argo CD l'a supprimé en quelques secondes : retour à 2 pods, car Git dit `replicas: 2`.
- Précieux : il annule les modifications manuelles ou accidentelles, et le cluster reste identique à Git.
- Gênant : lors d'un dépannage ou d'une urgence, une modification manuelle (scale, correctif temporaire) est annulée aussitôt.

**Q10.** Pourquoi a-t-on réglé l'intervalle de lecture de Git à 30 s ? Comment Argo CD serait-il prévenu d'un commit en entreprise ?

- Par défaut Argo CD relit Git toutes les 3 minutes. À 30 s, on voit les changements plus vite pendant le TP.
- En entreprise : un webhook GitHub/GitLab prévient Argo CD dès le push, sans attendre l'intervalle.

## Partie 4 — Release de bout en bout

**Q11.** Après le push du nouveau titre sans tag, pourquoi le site n'a-t-il pas changé ? Distinguez intégration continue, livraison continue et déploiement continu.

- Sans tag, seul `ci.yml` s'exécute (tests). Aucune image n'est construite et `k8s/` n'est pas modifié, donc Argo CD ne change rien.
- **Intégration continue** : build et tests automatiques à chaque push.
- **Livraison continue** : chaque version validée est prête à être déployée, mais le déploiement est déclenché à la main (ici, le tag).
- **Déploiement continu** : chaque changement validé est déployé automatiquement en production, sans action humaine.

**Q12.** Décrivez la chaîne qui va du tag `v0.3.0` aux nouveaux pods en citant chaque job et qui fait quoi. Pourquoi le commit du bot ne relance-t-il aucun workflow ?

1. `ci` : lance lint et tests.
2. `image` : construit l'image du front et la pousse sur GHCR (`cours-front:0.3.0`).
3. `livrer` : `kustomize edit set image` écrit la nouvelle version dans `k8s/kustomization.yaml`, et le bot commite et pousse sur `main`.
4. Argo CD détecte le commit et déploie : rolling update des pods du front.

Le commit du bot est poussé avec le `GITHUB_TOKEN`, et GitHub ne déclenche pas de nouveau workflow pour les événements créés par ce jeton. Cela évite les boucles infinies. De plus, `release.yml` ne réagit qu'aux tags.

**Q13.** `v0.3.1` : quel job a échoué, lesquels ont été ignorés ? Pourquoi le cluster n'a-t-il pas bougé ?

- `ci / tests` a échoué (test du tri). `image` et `livrer` ont été ignorés (*skipped*), à cause de `needs`.
- Aucune image n'a été publiée et `k8s/` n'a pas changé, donc Argo CD n'a rien à déployer. Le cluster reste en 0.3.0.

**Q14.** Rollback par `git revert` ou par le bouton *Rollback* d'Argo CD : pourquoi Git ? Que montre `git log --oneline k8s/kustomization.yaml` ?

- Git est la source de vérité. Le bouton Rollback contourne Git : Argo CD le refuse avec la synchronisation automatique, ou l'annulerait quelques secondes plus tard. Un `git revert` laisse une trace, est relu et auditable, et le cluster suit.
- La commande montre l'historique des versions déployées : `827b565 Livre ...cours-front:0.3.0`, `6c428ea Déploie le front sur Kubernetes`, `309d1e5 TP5 — dépôt de départ`.

**Q15.** Pourquoi `ImagePullBackOff` quand le package est privé ? Comment déployer depuis un registre privé ?

- minikube télécharge l'image sans identifiants : le registre refuse (accès refusé), donc le pod ne démarre pas et Kubernetes réessaie avec un délai croissant.
- Solution : créer un Secret `docker-registry` (utilisateur et token avec `read:packages`) et le référencer dans `imagePullSecrets` du pod (ou du ServiceAccount).

## Partie 5 — Synthèse

**Q16.** Comparez la séance 6 et ce TP (Jenkins / GitHub Actions, Ansible / Argo CD, Compose / Kubernetes, Nexus / GHCR) : un avantage de chaque côté. Kustomize ou Helm : lequel pour votre application, lequel pour installer Argo CD, et pourquoi ?

- Jenkins : contrôle total, et serveur auto-hébergé. GitHub Actions : rien à installer, runners fournis, config en YAML versionnée.
- Ansible : simple pour configurer une VM. Argo CD : état voulu dans Git, correction automatique des dérives, rollback par Git.
- Compose : simple et léger pour un poste ou une VM. Kubernetes : auto-guérison, réplicas, mises à jour progressives.
- Nexus : registre privé auto-hébergé et polyvalent (npm, Docker...). GHCR : intégré à GitHub, sans serveur à gérer.
- **Kustomize** pour notre application : peu de YAML, juste les versions d'images à changer, et c'est intégré à `kubectl`.
- **Helm** pour installer Argo CD : application tierce complexe, fournie en chart, configurable avec `values.yaml`, avec mises à jour de version faciles.

**Q17.** Les tests E2E Playwright ne font pas partie de la chaîne. Où les placeriez-vous dans une chaîne GitOps ?

Après le déploiement dans un environnement de préproduction : Argo CD synchronise la version, puis un job (ou workflow) lance Playwright contre l'URL de préprod. Si les tests passent, on promeut la version vers la production. Ils ne peuvent pas être dans `ci.yml`, car ils ont besoin de l'application déployée.
