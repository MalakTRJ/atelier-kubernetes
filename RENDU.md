# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** MOUKHLISSE Malak
**Groupe :** I2-APP-RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >3 nœuds, tous en `Ready`. `k3d-lab-server-0` a le rôle `control-plane` : il héberge l'API Server et le scheduler, qui décide sur quel nœud placer les pods. `k3d-lab-agent-0` et `k3d-lab-agent-1` (rôle `<none>`) sont les workers qui exécutent les pods. Les trois tournent avec k3s v1.35.5 et ont chacun une IP interne (172.18.0.2 à 172.18.0.4).
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >`docker ps` montre 4 conteneurs : les 3 nœuds du cluster (`k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1`, image `rancher/k3s:v1.35.5-k3s1`) et `k3d-lab-serverlb` (image `k3d-proxy`), le load balancer placé devant le cluster. Dans k3d, un nœud est un conteneur Docker qui fait tourner k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >Un Deployment (`deployment.apps/web`), qui a créé un ReplicaSet (`replicaset.apps/web-68d995574f`), qui a lui-même créé un Pod (`web-68d995574f-jrl9s`). Le Service `web` (ClusterIP, port 80) vient de la commande `kubectl expose`, pas de `create deployment`.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >L'ancien pod `web-68d995574f-jrl9s` s'est arrêté, et un nouveau pod `web-68d995574f-9psk5` (nom différent) a été recréé automatiquement en 2 secondes. Je n'avais pas créé un pod mais un Deployment et donc son ReplicaSet doit maintenir 1 réplica en vie. Dès qu'il constate un écart entre l'état désiré (1 pod) et l'état réel (0 pod), il recrée un pod : c'est la boucle de réconciliation de Kubernetes (auto-réparation).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. Après la suppression, le nouveau pod affiche de nouveau la page « Welcome to nginx! ». Le système de fichiers d'un conteneur est éphémère : la modification faite avec `kubectl exec` n'existait que dans l'ancien conteneur. Le ReplicaSet a recréé un pod à partir de l'image `nginx` d'origine, qui ne contient pas mon fichier. Pour qu'une modification survive, il faut la décrire en dehors du conteneur (fichier YAML, ConfigMap, volume).
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Même si on le lance vers le Service (`svc/web`), `kubectl port-forward` choisit un seul pod au démarrage et crée le tunnel directement vers lui. Quand ce pod est supprimé, le tunnel pointe vers un pod qui n'existe plus et donc il ne se reconnecte pas tout seul au nouveau pod, et il faut le relancer. 

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >`kubectl create` est impératif : on donne un ordre (« crée cet objet »), et la commande échoue si l'objet existe déjà. `kubectl apply -f` est déclaratif : on décrit l'état désiré dans un fichier YAML, et Kubernetes compare ce fichier à l'état actuel du cluster, puis crée ou met à jour seulement ce qui diffère. 
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le `selector` (`app: site`) indique au Service quels pods doivent recevoir le trafic : tous ceux qui portent ce label. S'il ne correspond à aucun pod, le Service existe mais n'a aucun endpoint (`kubectl get endpoints site` est vide) : les requêtes n'aboutissent pas et le site est inaccessible, sans message d'erreur explicite.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
    ```
   NAME                    READY   STATUS    RESTARTS   AGE     IP          NODE               NOMINATED NODE   READINESS GATES
   site-75f59bddc5-k8nbq   1/1     Running   0          10s     10.42.1.6   k3d-lab-agent-0    <none>           <none>
   site-75f59bddc5-qcjrk   1/1     Running   0          3m17s   10.42.2.8   k3d-lab-agent-1    <none>           <none>
   site-75f59bddc5-vbcmp   1/1     Running   0          10s     10.42.0.7   k3d-lab-server-0   <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le nouveau pod `site-74744d7bc6-ngqp5` est resté en `0/1` avec le statut `ErrImagePull`, puis `ImagePullBackOff`. La commande `kubectl describe pod site-74744d7bc6-ngqp5` donne la cause dans la section Events : `failed to resolve reference "docker.io/library/nginx:9.99": not found`. Le tag `9.99` n'existe pas sur Docker Hub, donc le kubelet ne peut pas télécharger l'image ; il réessaie à intervalles croissants (BackOff).
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. `kubectl get pods` montrait toujours les 3 anciens pods `site-d97c6ddfb-...` en `Running` à côté du pod en erreur. Pendant un rolling update, Kubernetes ne supprime un ancien pod que lorsque le nouveau est prêt. Le nouveau pod ne devenant jamais prêt, la mise à jour est restée bloquée et les 3 anciens pods (nginx 1.28) ont continué à servir le site. Le Service n'envoie le trafic qu'aux pods prêts.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://friendly-goggles-7vj9467p5qwpfrwxw-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >Oui. `kubectl get deploy mario -o yaml` affiche un Deployment Kubernetes classique, de même nature que `site` ou `web` (Portainer ajoute seulement quelques labels/annotations qui lui sont propres). Inversement, Portainer affiche `site` et `web` (marqués « External ») alors qu'ils ont été créés avec `kubectl`. Les deux outils parlent au même composant : l'API Server (kube-apiserver) du control plane. `kubectl` s'y connecte depuis le Codespace avec le kubeconfig, et Portainer depuis l'intérieur du cluster grâce à son ServiceAccount.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >A – Ingress: Ingress `site` → Service `site:80`, exposé par Traefik sur le port 8081. Après suppression des pods, le site reste accessible sans rien relancer, contrairement au `port-forward` (attaché à un seul pod), car l'Ingress passe par le Service qui suit automatiquement les nouveaux pods.
    > B – Probes et ressources : ajout d'une `readinessProbe` HTTP sur `/` et de requests/limits (50m/100m CPU, 32Mi/64Mi mémoire). Avec une probe sur `/nope`, le nouveau pod est resté `0/1` Running (Readiness probe failed: 404) : il tourne mais ne reçoit aucun trafic, le rolling update reste bloqué et les 3 anciens pods continuent de servir le site.
    > Remarque : `kubectl set image` et `rollout undo` modifient le cluster sans mettre à jour le YAML (warning `last-applied-configuration`) ; c'est le dépôt Git qui doit faire foi (GitOps).

**Score obtenu avec `./scripts/check.sh` :** 18/18
