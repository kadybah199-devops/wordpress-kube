# 🚀 Mini-Projet : Déploiement de WordPress sur Kubernetes

Déploiement complet de WordPress avec MySQL sur Kubernetes en utilisant des **manifests YAML** (sans Helm).

---

## 📁 Structure du projet

```
wordpress-k8s/
├── mysql/
│   ├── mysql-secret.yaml       # Secret pour les credentials MySQL
│   ├── mysql-pv-pvc.yaml       # PersistentVolume + PersistentVolumeClaim MySQL
│   ├── mysql-deployment.yaml   # Déploiement MySQL (1 réplica)
│   └── mysql-service.yaml      # Service ClusterIP MySQL
├── wordpress/
│   ├── wordpress-pv-pvc.yaml   # PersistentVolume + PersistentVolumeClaim WordPress
│   ├── wordpress-deployment.yaml # Déploiement WordPress
│   └── wordpress-service.yaml  # Service NodePort WordPress
└── README.md
```

---

## 🏗️ Architecture

```
                        ┌─────────────────────────────────────────┐
                        │             Kubernetes Cluster           │
                        │                                          │
  Internet/User         │   ┌─────────────┐    ┌──────────────┐  │
       │                │   │  WordPress  │    │    MySQL     │  │
       │  NodePort      │   │  Deployment │    │  Deployment  │  │
       └──:30080───────►│──►│  (Pod)      │───►│  (Pod)       │  │
                        │   │             │    │              │  │
                        │   └──────┬──────┘    └──────┬───────┘  │
                        │          │                   │          │
                        │   ┌──────▼──────┐    ┌──────▼───────┐  │
                        │   │  Service    │    │   Service    │  │
                        │   │  NodePort   │    │  ClusterIP   │  │
                        │   │  :30080     │    │   :3306      │  │
                        │   └─────────────┘    └──────────────┘  │
                        │                                          │
                        │   ┌─────────────┐    ┌──────────────┐  │
                        │   │  WP Volume  │    │  MySQL Vol.  │  │
                        │   │ /data/word- │    │ /data/mysql  │  │
                        │   │   press     │    │  (hostPath)  │  │
                        │   └─────────────┘    └──────────────┘  │
                        └─────────────────────────────────────────┘
```

---

## 📋 Prérequis

- Un cluster Kubernetes fonctionnel (Minikube, Kind, K3s, etc.)
- `kubectl` configuré et connecté au cluster
- Accès aux nœuds pour les volumes `hostPath`

---

## 🚀 Déploiement

### Étape 1 — Créer les répertoires de données sur le nœud

Sur chaque nœud Kubernetes (ou le nœud principal pour Minikube) :

```bash
sudo mkdir -p /data/mysql
sudo mkdir -p /data/wordpress
sudo chmod 777 /data/mysql /data/wordpress
```

> ⚠️ Si vous utilisez **Minikube**, exécutez ces commandes à l'intérieur de la VM :
> ```bash
> minikube ssh
> sudo mkdir -p /data/mysql /data/wordpress
> sudo chmod 777 /data/mysql /data/wordpress
> exit
> ```

---

### Étape 2 — Déployer MySQL

Appliquez les manifests MySQL dans l'ordre :

```bash
# 1. Secret (credentials)
kubectl apply -f mysql/mysql-secret.yaml

# 2. Volumes persistants
kubectl apply -f mysql/mysql-pv-pvc.yaml

# 3. Déploiement MySQL
kubectl apply -f mysql/mysql-deployment.yaml

# 4. Service ClusterIP
kubectl apply -f mysql/mysql-service.yaml
```

Vérifiez que MySQL est prêt :

```bash
kubectl get pods -l app=mysql
kubectl get svc mysql
```

Attendez que le pod soit en état `Running` avant de continuer.

---

### Étape 3 — Déployer WordPress

```bash
# 1. Volumes persistants
kubectl apply -f wordpress/wordpress-pv-pvc.yaml

# 2. Déploiement WordPress
kubectl apply -f wordpress/wordpress-deployment.yaml

# 3. Service NodePort
kubectl apply -f wordpress/wordpress-service.yaml
```

Vérifiez que WordPress est prêt :

```bash
kubectl get pods -l app=wordpress
kubectl get svc wordpress
```

---

### Étape 4 — Accéder à WordPress

#### Minikube

```bash
minikube service wordpress --url
```

#### Cluster standard

```bash
# Récupérer l'IP d'un nœud
kubectl get nodes -o wide

# Accéder via :
http://<NODE_IP>:30080
```

---

## 🔍 Vérification et débogage

### État global du déploiement

```bash
kubectl get all -l 'app in (mysql, wordpress)'
```

### Vérifier les volumes

```bash
kubectl get pv,pvc
```

### Logs des pods

```bash
# Logs MySQL
kubectl logs -l app=mysql -f

# Logs WordPress
kubectl logs -l app=wordpress -f
```

### Décrire un pod en cas d'erreur

```bash
kubectl describe pod -l app=mysql
kubectl describe pod -l app=wordpress
```

### Tester la connexion MySQL depuis WordPress

```bash
# Entrer dans le pod WordPress
kubectl exec -it $(kubectl get pod -l app=wordpress -o jsonpath='{.items[0].metadata.name}') -- bash

# Depuis le pod, tester la connexion MySQL
apt-get install -y default-mysql-client
mysql -h mysql -u wordpress -pwordpresspassword123 wordpress
```

---

## 🛑 Suppression du déploiement

```bash
# Supprimer WordPress
kubectl delete -f wordpress/

# Supprimer MySQL
kubectl delete -f mysql/
```

---

## 📝 Détails des manifests

### Secret (`mysql-secret.yaml`)
Stocke les credentials de la base de données de manière sécurisée. Les valeurs sont encodées en base64 par Kubernetes. Utilisé par les deux déploiements via `secretKeyRef`.

### PersistentVolume & PVC
- **MySQL PV/PVC** : 5Gi, monté sur `/data/mysql` du nœud → `/var/lib/mysql` dans le container
- **WordPress PV/PVC** : 10Gi, monté sur `/data/wordpress` du nœud → `/var/www/html` dans le container
- Type `hostPath` : les données survivent aux redémarrages de pods

### Deployment MySQL
- Image : `mysql:8.0`
- Stratégie `Recreate` : évite les conflits de verrous MySQL
- 1 seul réplica (cohérence des données)
- Health checks via `mysqladmin ping`

### Service MySQL (ClusterIP)
- Accessible uniquement depuis l'intérieur du cluster
- DNS interne : `mysql.default.svc.cluster.local` (ou simplement `mysql`)
- Port `3306`

### Deployment WordPress
- Image : `wordpress:6.4-apache`
- Variable `WORDPRESS_DB_HOST=mysql:3306` → résolution DNS interne vers le service MySQL
- Health checks via HTTP sur `/wp-login.php`

### Service WordPress (NodePort)
- Exposé sur le port `30080` de chaque nœud
- Accessible depuis l'extérieur du cluster

---

## 🔐 Bonnes pratiques appliquées

- ✅ Credentials stockés dans un **Secret** Kubernetes (pas en clair dans le Deployment)
- ✅ **Ressources limitées** (`requests` et `limits`) pour chaque container
- ✅ **Health checks** (`livenessProbe` et `readinessProbe`) configurés
- ✅ **Labels cohérents** sur toutes les ressources
- ✅ **Stratégie Recreate** pour MySQL (évite la corruption de données)
- ✅ **Données persistantes** sur le nœud via `hostPath` dans `/data/`
- ✅ Séparation claire MySQL / WordPress en sous-dossiers

---

## 📬 Soumission

Une fois le déploiement validé, poussez vos manifests sur GitHub et envoyez le lien à :
**eazytrainingfr@gmail.com**
