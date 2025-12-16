# 🛡️ AIGIS LAB: Zero-Trust & Runtime Security

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![Falco](https://img.shields.io/badge/Falco-Runtime_Security-blue?style=for-the-badge)

> **Projet Éducatif DevSecOps** - Implémentation d'une surveillance de sécurité "Runtime" (Temps réel) sur Kubernetes avec la technologie eBPF.

---

## 📋 Présentation du Projet

Ce projet est une Preuve de Concept (POC) démontrant comment sécuriser une infrastructure moderne. L'objectif n'est pas seulement de déployer une application, mais de surveiller son comportement interne pour détecter des intrusions *post-exploitation* (une fois que le hacker est entré).

### L'Architecture
* **Infrastructure :** Cluster Kubernetes local (via **Kind**) tournant sur Docker.
* **Cible (Victime) :** Un pod Nginx standard vulnérable.
* **Défense (Gardien) :** **Falco** (projet CNCF) utilisant la technologie **eBPF** pour écouter les appels système (Syscalls) directement dans le noyau Linux.

---

## 📂 PARTIE 1 : Les Fichiers de Configuration (Infrastructure as Code)

*Pour reproduire ce lab, vous devez créer ces deux fichiers sur votre machine.*

### 📄 Fichier 1 : `kind-config.yaml`
*Ce fichier configure l'infrastructure. Il est vital car il monte les volumes `/dev` de la machine hôte vers le cluster pour que la sonde eBPF puisse fonctionner.*

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: aigis
nodes:
  - role: control-plane
    image: kindest/node:v1.27.3
    extraMounts:
      # VITAL : Nécessaire pour Falco/eBPF (accès aux périphériques)
      - hostPath: /dev
        containerPath: /dev
      # VITAL : Pour que les outils parlent à Docker
      - hostPath: /var/run/docker.sock
        containerPath: /var/run/docker.sock
      # OPTIONNEL : Modules noyau en lecture seule
      - hostPath: /lib/modules
        containerPath: /lib/modules
        readOnly: true
  - role: worker
    image: kindest/node:v1.27.3
    extraMounts:
      - hostPath: /dev
        containerPath: /dev
      - hostPath: /var/run/docker.sock
        containerPath: /var/run/docker.sock
      - hostPath: /lib/modules
        containerPath: /lib/modules
        readOnly: true
````

### 📄 Fichier 2 : `nginx-pod.yaml`

*Ce fichier déploie l'application cible. C'est un serveur web standard qui servira de "victime".*

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-target
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

-----

## 🚀 PARTIE 2 : Guide d'Installation

### Pré-requis

  * Docker Desktop
  * Kind (`go install sigs.k8s.io/kind@v0.20.0`)
  * Kubectl
  * Helm

### Étape 1 : Démarrage du Cluster

Nous lançons le cluster avec notre configuration spécifique.

```bash
kind create cluster --config kind-config.yaml --name aigis
```

### Étape 2 : Installation du Système de Sécurité (Falco)

Nous utilisons Helm pour installer Falco en mode "Modern eBPF", optimisé pour les noyaux récents.

```bash
helm repo add falcosecurity [https://falcosecurity.github.io/charts](https://falcosecurity.github.io/charts)
helm repo update
helm install falco falcosecurity/falco \
  --set driver.kind=modern_ebpf \
  --set tty=true \
  --namespace falco \
  --create-namespace
```

### Étape 3 : Déploiement de la Cible

```bash
kubectl apply -f nginx-pod.yaml
```

-----

## 🕵️ PARTIE 3 : Scénario d'Attaque (POC)

Le but est de simuler une **exfiltration de données**. Un attaquant parvient à exécuter un shell dans le conteneur et tente de lire le fichier des mots de passe.

**1. Mise en place de la surveillance (Terminal A) :**
Ouvrez un terminal pour écouter les logs de sécurité.

```bash
kubectl logs -f -l app.kubernetes.io/name=falco -n falco
```

**2. Exécution de l'attaque (Terminal B) :**
Nous simulons le pirate qui entre dans le conteneur et lit `/etc/shadow`.

```bash
kubectl exec -it nginx-target -- cat /etc/shadow
```

### ✅ Résultat (Preuve de détection)

Falco intercepte l'appel système `openat` sur le fichier sensible `/etc/shadow` et lève une alerte immédiate dans le Terminal A :

> `Warning Sensitive file opened for reading by non-trusted program | command=cat /etc/shadow ...`

-----

## 🧠 FAQ & Analyse Technique

**Q: Pourquoi un pare-feu classique ne suffit-il pas ?**
R: Un pare-feu protège l'entrée du réseau (périmètre). Ici, l'attaque vient de l'intérieur (post-exploitation). Seule une analyse comportementale (Runtime Security) peut détecter qu'un serveur web "légitime" se met soudain à lire des mots de passe.

**Q: Est-ce que j'ai exposé mes vrais mots de passe ?**
R: Non. Le fichier `/etc/shadow` lu est celui du **conteneur** (fictif), pas celui de votre machine hôte. L'environnement est isolé (Sandbox).

**Q: Comment fonctionne la détection ?**
R: Falco utilise eBPF pour se greffer sur le noyau Linux. Chaque fois qu'une application demande au noyau d'ouvrir un fichier, Falco vérifie si cette action correspond à une règle suspecte.

-----

*Projet réalisé pour démonstration technique DevSecOps.*