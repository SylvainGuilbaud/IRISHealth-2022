# Exemple : Web Gateway avec une instance IRIS for Health 2022.1

Ce projet **Docker Compose** déploie deux conteneurs :
- **IRIS for Health 2022.1** (application principale)  
- **Web Gateway autonome** (basé sur Apache)

---

## 🧩 Prérequis

- Docker et Docker Compose installés  
- Une **clé de licence IRIS** valide (`iris.key`)

---

## 🔑 Installation de la licence

Avant de démarrer, copiez votre fichier de licence **`iris.key`** dans les répertoires du projet, aux emplacements suivants :

```bash
./IRIS/2022/key/iris.key
./IRIS/key/iris.key
```

## 🚀 Démarrage du conteneur

```bash
./start.sh
```
