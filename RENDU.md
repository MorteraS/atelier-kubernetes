# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Fahim Maxime
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > `kubectl get nodes` affiche 3 nœuds.
      - `k3d-lab-server-0` : c'est le cerveau du cluster. Il gère et contrôle Kubernetes.
      - `k3d-lab-agent-0` : il exécute les applications et les Pods.
      - `k3d-lab-agent-1` : il exécute également les applications et les Pods.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >`docker ps` affiche les conteneurs Docker qui font tourner le cluster k3d. On voit 4 conteneurs : 1 serveur, 2 agents et 1 load balancer. Dans k3d, un nœud est concrètement un conteneur Docker qui fait tourner Kubernetes (K3s).

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > `kubectl create deployment web --image=nginx` a créé :

   - Un Deployment `web` : il gère le déploiement de l'application Nginx.
   - Un ReplicaSet : il veille à maintenir le nombre de Pods demandé.
   - Un Pod : il exécute le conteneur Nginx.

La commande `kubectl expose deployment web --port=80` a également créé un Service `web` pour accéder à l'application.

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Le Pod a été supprimé, puis Kubernetes en a automatiquement créé un nouveau. Le nouveau Pod a un nom différent et son statut est passé de `Pending` à `Running`. Cela s'est produit parce que le ReplicaSet veille à maintenir le nombre de Pods demandé (1 dans notre cas).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non, le message « Bienvenue sur mon site Web » n'a pas survécu. Il était stocké directement dans le conteneur. Quand le Pod a été supprimé, le conteneur a été détruit et un nouveau Pod a été créé sans le message personnalisé. Pour conserver les données, il faut utiliser un volume persistant (PersistentVolume).

6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le `port-forward` était lié à l'ancien Pod. Quand celui-ci a été supprimé, la connexion a été interrompue. Il faut donc relancer la commande `kubectl port-forward` pour accéder au nouveau Pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >`kubectl create` permet de créer un nouvel objet Kubernetes. `kubectl apply` permet de créer ou de mettre à jour un objet à partir d'un fichier YAML. Il est donc pratique pour modifier une configuration existante.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le `selector` d'un Service sert à trouver les Pods auxquels il doit envoyer le trafic grâce à leurs labels. Si aucun Pod ne correspond, le Service n'a aucun Pod vers lequel envoyer les requêtes et le site ne sera pas accessible.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                   READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
   site-75775484b-66pwx   1/1     Running   0          6m27s   10.42.1.6   k3d-lab-server-0   <none>           <none>
   site-75775484b-7c4p5   1/1     Running   0          23s     10.42.0.6   k3d-lab-agent-0    <none>           <none>
   site-75775484b-c5jch   1/1     Running   0          23s     10.42.2.7   k3d-lab-agent-1    <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Avec l'image `nginx:9.99`, le Pod avait le statut `ErrImagePull`, car cette image n'existe pas. La commande `kubectl describe pod <pod>` permet de voir la cause de l'erreur.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Non, le site n'était plus totalement accessible. Les nouveaux Pods ne pouvaient pas démarrer à cause de l'image invalide. Les anciens Pods pouvaient encore fonctionner pendant le déploiement, mais une fois supprimés, le site ne pouvait plus répondre correctement.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://bookish-xylophone-5w4gg45p564f77p4-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >J'ai retrouvé le Deployment `mario` avec la commande `kubectl get deploy mario -o yaml`. Oui, Portainer et `kubectl` communiquent avec le même composant : l'API Server de Kubernetes.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >Question : si tu supprimes des Pods, le site reste-t-il accessible ? Oui, car Kubernetes recrée automatiquement les Pods et l'Ingress continue d'envoyer le trafic vers les Pods disponibles.

    >Bonus B : La readinessProbe vérifie si le conteneur est prêt à recevoir du trafic. Si on utilise le chemin /nope, la vérification échoue car la page n'existe pas. Le Pod reste Running mais passe en NotReady. Le Service n'envoie donc plus de trafic vers ce Pod. Les requests définissent les ressources minimales demandées et les limits définissent les ressources maximales autorisées.

    >Bonus C : Les Pods présents sur agent-0 ont été déplacés ou recréés sur les autres nœuds disponibles. Après le uncordon, le nœud peut accueillir de nouveaux Pods. Les anciens Pods ne reviennent pas automatiquement car Kubernetes crée de nouveaux Pods pour remplacer ceux qui ont été supprimés.

    >Bonus D : J'ai créé un namespace appelé prod et j'y ai déployé une deuxième copie de mon site. Les deux environnements possèdent leurs propres Deployments, Pods, Services et ConfigMaps. Dans Portainer, on peut voir les ressources séparément en sélectionnant le namespace souhaité. Les namespaces permettent donc d'isoler et d'organiser les ressources dans un même cluster Kubernetes.
---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
