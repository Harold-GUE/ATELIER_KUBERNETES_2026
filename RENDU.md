# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :**
**Groupe :**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Il affiche 3 noeuds
   > 3d-lab-server-0 (Role :control-plane) : C'est le nœud maître du cluster. Il héberge les composants du plan de contrôle de Kubernetes qui orchestrent et gèrent l'ensemble du cluster
   > k3d-lab-agent-0 et k3d-lab-agent-1 (Rôle affiché <none>, soit worker nodes) : Ce sont les nœuds de travail. Leur rôle est d'exécuter les applications (les Pods et conteneurs) assignées par le control-plane.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >3 conteneurs rancher/k3s (k3d-lab-server-0, k3d-lab-agent-0, k3d-lab-agent-1) qui constituent les nœuds du cluster.
   >1 conteneur k3d-proxy (k3d-lab-serverlb) qui sert de load balancer pour rediriger les ports de l'hôte (8081 et 34947) vers le cluster.
   >Concrètement, un « nœud » dans k3d est simplement un conteneur Docker exécutant une instance légère de k3s (qui héberge ensuite les Pods).

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >La commande kubectl create deployment a créé trois objets liés : le Deployment (deployment.apps/web), le ReplicaSet (replicaset.apps/web-68d995574f) et le Pod (pod/web-68d995574f-fdvs8).
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Le pod a été supprimé (Terminating), puis un nouveau pod (avec un nouveau suffixe aléatoire) a été recréé immédiatement et est passé à l'état Running.
   >Pourquoi : Le Deployment (via son ReplicaSet) surveille l'état du cluster en continu. Dès qu'un pod disparaît, il en recrée automatiquement un nouveau pour maintenir l'état désiré (1 réplica actif).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non. Un Pod est éphémère et son système de fichiers n'est pas persistant : lors de sa suppression, le Deployment recrée un nouveau Pod vierge à partir de l'image nginx d'origine, effaçant toutes les modifications faites en direct.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >kubectl port-forward établit un tunnel TCP direct vers un Pod précis sélectionné au démarrage (et non vers le Service en continu). Lorsque ce Pod a été supprimé, la connexion a été rompue et le tunnel ne se reconnecte pas automatiquement au nouveau Pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create est impératif : il crée un objet une seule fois et échoue s'il existe déjà (« AlreadyExists »).
kubectl apply est déclaratif : il lit un fichier YAML qui décrit l'état voulu. Il crée l'objet s'il n'existe pas, ou le met à jour s'il existe déjà. On peut donc le relancer après chaque modification du fichier, comme pour changer la page dans configmap.yaml.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector indique au Service à quels pods envoyer le trafic, grâce à leurs labels (ici app: site).
S'il ne correspond à aucun pod, le Service n'a aucun endpoint (kubectl get endpoints site est vide) : il existe toujours, mais le trafic n'arrive nulle part et le site est inaccessible (le port-forward échoue).

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```NAME                   READY   STATUS         RESTARTS   AGE     IP           NODE               NOMINATED NODE   READINESS GATES
site-5cc664db9c-5pwj2  1/1     Running        0          7m10s   10.42.0.7    k3d-lab-agent-0    <none>           <none>
site-5cc664db9c-phh8s  1/1     Running        0          7m5s    10.42.1.8    k3d-lab-server-0   <none>           <none>
site-5cc664db9c-ptzfh  1/1     Running        0          6m56s   10.42.2.6    k3d-lab-agent-1    <none>           <none>
site-fc576997-b9b7c    0/1     ErrImagePull   0          6m12s   10.42.0.8    k3d-lab-agent-0    <none>           <none>  ```
Les 3 réplicas sont répartis sur les 3 nœuds du cluster : un sur k3d-lab-agent-0, un sur k3d-lab-server-0 et un sur k3d-lab-agent-1. Le scheduler de Kubernetes les a placés automatiquement. Le 4ᵉ pod (ErrImagePull) est la version cassée nginx:9.99 de l'exercice 5.3.

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le pod était en ErrImagePull puis ImagePullBackOff (0/1). La commande kubectl describe pod site-fc576997-b9b7c (section Events) a montré la cause : Failed to pull image "nginx:9.99" ... NotFound. Cette version de l'image n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui. Grâce au rolling update, Kubernetes ne supprime les anciens pods que lorsque le nouveau est prêt. Le nouveau pod n'a jamais démarré, donc les 3 anciens pods (nginx:1.28) ont continué de tourner et le Service leur envoyait toujours le trafic.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://silver-acorn-775xx59q4pr4347-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >kubectl get deploy mario affiche bien le Deployment créé par Portainer. C'est un Deployment classique, avec en plus des labels Portainer (io.portainer...).
Oui, ils parlent au même composant : l'API Server (kube-apiserver) de Kubernetes.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
