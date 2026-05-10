# 🔐 OverTheWire — Bandit Wargame: Rapport de Sécurité Web

> **Objectif :** Découvrir et exploiter des vulnérabilités web à travers les niveaux du wargame [Bandit](https://overthewire.org/wargames/bandit/) proposé par OverTheWire.

---

## 📋 Table des Matières

- [Introduction](#-introduction)
- [Méthodologie](#-méthodologie)
- [Environnement de Travail](#-environnement-de-travail)
- [Niveaux Résolus](#-niveaux-résolus)
  - [Niveau 0 → 1](#niveau-0--1)
  - [Niveau 1 → 2](#niveau-1--2)
  - [Niveau 2 → 3](#niveau-2--3)
  - [Niveau 3 → 4](#niveau-3--4)
  - [Niveau 4 → 5](#niveau-4--5)
  - [Niveau 5 → 6](#niveau-5--6)
  - [Niveau 6 → 7](#niveau-6--7)
  - [Niveau 7 → 8](#niveau-7--8)
  - [Niveau 8 → 9](#niveau-8--9)
  - [Niveau 9 → 10](#niveau-9--10)
  - [Niveau 10 → 11](#niveau-10--11)
  - [Niveau 11 → 12](#niveau-11--12)
  - [Niveau 12 → 13](#niveau-12--13)
  - [Niveau 13 → 14](#niveau-13--14)
  - [Niveau 14 → 15](#niveau-14--15)
  - [Niveau 15 → 16](#niveau-15--16)
  - [Niveau 16 → 17](#niveau-16--17)
- [Synthèse des Vulnérabilités](#-synthèse-des-vulnérabilités)
- [Recommandations & Solutions](#-recommandations--solutions)
- [Conclusion](#-conclusion)

---

## 🧭 Introduction

Le wargame **Bandit** est une plateforme d'apprentissage de la sécurité informatique proposée par [OverTheWire](https://overthewire.org). Il est conçu pour les débutants souhaitant acquérir des compétences pratiques en ligne de commande Linux, en sécurité réseau et en exploitation de vulnérabilités.

Chaque niveau fournit un mot de passe pour accéder au niveau suivant via SSH, en exploitant des fichiers cachés, des permissions mal configurées, des encodages, des protocoles réseau, etc.

**Connexion de base :**
```bash
ssh banditX@bandit.labs.overthewire.org -p 2220
# X = numéro du niveau
```

---

## 🔬 Méthodologie

Pour chaque niveau, la démarche suivie est :

1. **Reconnaissance** — Analyse de l'environnement du niveau (fichiers, permissions, processus)
2. **Identification** — Identification de la vulnérabilité ou de la technique requise
3. **Exploitation** — Application de la technique pour récupérer le mot de passe
4. **Documentation** — Documenter les commandes utilisées et les concepts appris
5. **Remédiation** — Proposer une solution pour corriger la faille identifiée

---

## 🛠️ Environnement de Travail

| Paramètre | Valeur |
|-----------|--------|
| Système d'exploitation | Kali Linux / Ubuntu |
| Terminal | Bash / Zsh |
| Protocole | SSH (port 2220) |
| Hôte cible | `bandit.labs.overthewire.org` |
| Outils utilisés | `ssh`, `cat`, `ls`, `find`, `file`, `grep`, `strings`, `base64`, `xxd`, `nc`, `openssl`, `nmap` |

---

## 🎯 Niveaux Résolus

---

### Niveau 0 → 1

**🔗 Connexion :**
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
# Mot de passe : bandit0
```

**📌 Objectif :** Lire le fichier `readme` dans le répertoire home.

**🔍 Analyse :**
Le niveau d'introduction demande de se connecter via SSH et de lire un fichier contenant le mot de passe.

**💻 Commandes utilisées :**
```bash
ls -la
cat readme
```

**🗝️ Résultat :** Le mot de passe du niveau 1 est trouvé dans le fichier `readme`.

**🛡️ Vulnérabilité identifiée :** Stockage de credentials en clair dans un fichier texte accessible.

**✅ Remédiation :** Ne jamais stocker des mots de passe en clair. Utiliser un gestionnaire de secrets sécurisé (ex: HashiCorp Vault, AWS Secrets Manager).

---

### Niveau 1 → 2

**🔗 Connexion :**
```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

**📌 Objectif :** Lire un fichier nommé `-` (tiret).

**🔍 Analyse :**
Le fichier est nommé `-`, ce qui pose problème car le shell l'interprète comme l'entrée standard (`stdin`).

**💻 Commandes utilisées :**
```bash
ls -la
cat ./-
# ou
cat < -
```

**🗝️ Résultat :** Le fichier `./- ` contient le mot de passe.

**🛡️ Vulnérabilité identifiée :** Nommage de fichiers avec des caractères spéciaux pouvant tromper le shell.

**✅ Remédiation :** Valider et assainir les noms de fichiers. Éviter les caractères spéciaux dans les noms de fichiers système.

---

### Niveau 2 → 3

**📌 Objectif :** Lire un fichier dont le nom contient des espaces.

**🔍 Analyse :**
Le fichier `spaces in this filename` contient des espaces — il faut utiliser des guillemets ou des échappements.

**💻 Commandes utilisées :**
```bash
ls -la
cat "spaces in this filename"
# ou
cat spaces\ in\ this\ filename
```

**🗝️ Résultat :** Le mot de passe est dans le fichier aux espaces.

**🛡️ Vulnérabilité identifiée :** Mauvaise gestion des noms de fichiers avec espaces pouvant mener à des injections de commandes.

**✅ Remédiation :** Toujours utiliser des guillemets autour des chemins de fichiers dans les scripts. Mettre en place une politique de nommage stricte.

---

### Niveau 3 → 4

**📌 Objectif :** Trouver un fichier caché dans un répertoire.

**🔍 Analyse :**
Les fichiers cachés sous Linux commencent par un point (`.`). L'option `-a` de `ls` les affiche.

**💻 Commandes utilisées :**
```bash
ls -la
cd inhere/
ls -la
cat .hidden
```

**🗝️ Résultat :** Le fichier `.hidden` contient le mot de passe.

**🛡️ Vulnérabilité identifiée :** Dissimulation d'informations sensibles dans des fichiers cachés — sécurité par obscurité.

**✅ Remédiation :** La sécurité par obscurité n'est pas une vraie sécurité. Utiliser le chiffrement pour protéger les fichiers sensibles.

---

### Niveau 4 → 5

**📌 Objectif :** Trouver le seul fichier lisible par l'humain dans un répertoire.

**🔍 Analyse :**
Le répertoire `inhere/` contient plusieurs fichiers. Seul l'un d'eux est en ASCII (texte lisible).

**💻 Commandes utilisées :**
```bash
cd inhere/
file ./-file0*
# ou
for f in ./*; do file "$f"; done
cat ./-file07
```

**🗝️ Résultat :** La commande `file` permet d'identifier le type de données de chaque fichier.

**🛡️ Vulnérabilité identifiée :** Informations sensibles stockées parmi des données binaires sans protection d'accès.

**✅ Remédiation :** Mettre en place des ACL (Access Control Lists) et des permissions strictes sur les fichiers sensibles.

---

### Niveau 5 → 6

**📌 Objectif :** Trouver un fichier avec des propriétés spécifiques (lisible par l'humain, 1033 bytes, non exécutable).

**💻 Commandes utilisées :**
```bash
find ./inhere -type f -size 1033c ! -executable -readable
cat ./inhere/maybehere07/.file2
```

**🗝️ Résultat :** La commande `find` avec des critères combinés permet de cibler précisément le fichier.

**🛡️ Vulnérabilité identifiée :** Absence de contrôle d'accès granulaire sur les fichiers.

**✅ Remédiation :** Appliquer le principe du moindre privilège. Chaque fichier sensible doit avoir des permissions restrictives.

---

### Niveau 6 → 7

**📌 Objectif :** Trouver un fichier appartenant à `bandit7`, groupe `bandit6`, taille 33 bytes, n'importe où sur le système.

**💻 Commandes utilisées :**
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```

**🗝️ Résultat :** La redirection de `stderr` vers `/dev/null` filtre les erreurs de permission.

**🛡️ Vulnérabilité identifiée :** Fichier de mot de passe stocké dans un répertoire système avec des permissions inadéquates.

**✅ Remédiation :** Stocker les secrets dans des solutions dédiées (coffres-forts de secrets). Auditer régulièrement les fichiers sensibles du système.

---

### Niveau 7 → 8

**📌 Objectif :** Trouver le mot de passe dans un fichier texte volumineux, à côté du mot `millionth`.

**💻 Commandes utilisées :**
```bash
grep "millionth" data.txt
```

**🗝️ Résultat :** `grep` permet de filtrer efficacement les lignes contenant un pattern spécifique.

**🛡️ Vulnérabilité identifiée :** Stockage de données sensibles dans des fichiers journaux non protégés.

**✅ Remédiation :** Chiffrer les fichiers de logs contenant des informations sensibles. Mettre en place une gestion centralisée des logs sécurisée.

---

### Niveau 8 → 9

**📌 Objectif :** Trouver la seule ligne qui n'apparaît qu'une seule fois dans `data.txt`.

**💻 Commandes utilisées :**
```bash
sort data.txt | uniq -u
```

**🗝️ Résultat :** La combinaison `sort | uniq -u` isole les lignes uniques.

**🛡️ Vulnérabilité identifiée :** Technique de dissimulation par répétition — insuffisante comme mécanisme de sécurité.

**✅ Remédiation :** Utiliser des algorithmes de hachage cryptographiques (SHA-256, bcrypt) pour stocker les identifiants.

---

### Niveau 9 → 10

**📌 Objectif :** Trouver un mot de passe lisible dans un fichier binaire, précédé de plusieurs `=`.

**💻 Commandes utilisées :**
```bash
strings data.txt | grep "=="
```

**🗝️ Résultat :** La commande `strings` extrait les chaînes de caractères lisibles d'un fichier binaire.

**🛡️ Vulnérabilité identifiée :** Stockage de données sensibles en clair dans des fichiers binaires — facilement extractibles.

**✅ Remédiation :** Chiffrer systématiquement les données sensibles, même dans les fichiers binaires.

---

### Niveau 10 → 11

**📌 Objectif :** Décoder un fichier encodé en Base64.

**💻 Commandes utilisées :**
```bash
base64 -d data.txt
```

**🗝️ Résultat :** Base64 est un encodage, **pas un chiffrement** — les données sont facilement décodables.

**🛡️ Vulnérabilité identifiée :** Confusion entre encodage et chiffrement. Base64 n'offre aucune sécurité.

**✅ Remédiation :** Utiliser un chiffrement fort (AES-256, RSA) pour protéger les données sensibles. Ne jamais confondre encodage et chiffrement.

---

### Niveau 11 → 12

**📌 Objectif :** Décoder un fichier chiffré avec ROT13.

**💻 Commandes utilisées :**
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**🗝️ Résultat :** ROT13 est un chiffrement par substitution trivial — facilement cassable.

**🛡️ Vulnérabilité identifiée :** Utilisation d'un algorithme de chiffrement faible (chiffrement de César / ROT13).

**✅ Remédiation :** Utiliser des algorithmes cryptographiques modernes et standardisés (AES, ChaCha20). Éviter les chiffrements maison.

---

### Niveau 12 → 13

**📌 Objectif :** Extraire un fichier compressé plusieurs fois avec différents formats.

**🔍 Analyse :**
Le fichier est un dump hexadécimal d'un fichier compressé plusieurs fois (gzip, bzip2, tar).

**💻 Commandes utilisées :**
```bash
mkdir /tmp/work && cd /tmp/work
cp ~/data.txt .
xxd -r data.txt > data.bin

# Identifier le type et décompresser itérativement
file data.bin
mv data.bin data.gz && gunzip data.gz
file data
mv data data.bz2 && bzip2 -d data.bz2
# ... répéter selon les types identifiés
tar -xf data.tar
cat bandit8.password
```

**🗝️ Résultat :** Après plusieurs décompressions, le fichier texte final contient le mot de passe.

**🛡️ Vulnérabilité identifiée :** Sécurité par obscurité — la complexité de compression ne remplace pas le chiffrement.

**✅ Remédiation :** Chiffrer les données avant compression avec GPG ou OpenSSL.

---

### Niveau 13 → 14

**📌 Objectif :** Utiliser une clé SSH privée pour se connecter au niveau suivant.

**💻 Commandes utilisées :**
```bash
ls -la
# sshkey.private est présente
ssh -i sshkey.private bandit14@localhost -p 2220
cat /etc/bandit_pass/bandit14
```

**🗝️ Résultat :** La clé privée SSH permet de s'authentifier sans mot de passe.

**🛡️ Vulnérabilité identifiée :** Clé SSH privée accessible sans passphrase et avec des permissions trop larges.

**✅ Remédiation :**
- Toujours protéger les clés SSH avec une passphrase
- `chmod 600 sshkey.private`
- Utiliser des clés ED25519 modernes plutôt que RSA 1024-bit

---

### Niveau 14 → 15

**📌 Objectif :** Soumettre le mot de passe actuel au port 30000 sur localhost.

**💻 Commandes utilisées :**
```bash
cat /etc/bandit_pass/bandit14 | nc localhost 30000
# ou
echo "MOT_DE_PASSE" | nc localhost 30000
```

**🗝️ Résultat :** Le service sur le port 30000 retourne le mot de passe du niveau suivant.

**🛡️ Vulnérabilité identifiée :** Service réseau en clair (non chiffré) sur le réseau local.

**✅ Remédiation :** Utiliser TLS/SSL pour tout service réseau. Remplacer les connexions Netcat non chiffrées par des connexions OpenSSL ou SSH.

---

### Niveau 15 → 16

**📌 Objectif :** Soumettre le mot de passe au port 30001 via SSL/TLS.

**💻 Commandes utilisées :**
```bash
echo "MOT_DE_PASSE" | openssl s_client -connect localhost:30001 -quiet
```

**🗝️ Résultat :** La commande `openssl s_client` permet des connexions SSL/TLS depuis la ligne de commande.

**🛡️ Vulnérabilité identifiée :** Certificat SSL auto-signé sans vérification de l'autorité de certification.

**✅ Remédiation :** Utiliser des certificats signés par une CA de confiance. Mettre en place une validation stricte des certificats (ne pas utiliser `-quiet` en production).

---

### Niveau 16 → 17

**📌 Objectif :** Scanner les ports 31000-32000, trouver celui qui parle SSL, et récupérer une clé SSH.

**💻 Commandes utilisées :**
```bash
# Scanner les ports ouverts
nmap -sV -p 31000-32000 localhost

# Tester le port SSL qui retourne les données (pas d'écho)
echo "MOT_DE_PASSE" | openssl s_client -connect localhost:31790 -quiet

# Sauvegarder la clé SSH retournée
mkdir /tmp/level16 && chmod 700 /tmp/level16
# Coller la clé privée retournée dans un fichier
nano /tmp/level16/key.pem
chmod 600 /tmp/level16/key.pem
ssh -i /tmp/level16/key.pem bandit17@localhost -p 2220
```

**🗝️ Résultat :** Nmap identifie les services, OpenSSL s_client permet l'interaction SSL.

**🛡️ Vulnérabilité identifiée :** Ports non documentés exposant des services sensibles, absence de rate limiting sur les connexions.

**✅ Remédiation :**
- Mettre en place un pare-feu (iptables/nftables) limitant les ports exposés
- Implémenter le rate limiting et la détection d'anomalies
- Documenter et auditer tous les services actifs

---

## 📊 Synthèse des Vulnérabilités

| Niveau | Vulnérabilité | Catégorie | Criticité |
|--------|---------------|-----------|-----------|
| 0 → 1 | Credentials en clair | Mauvaise configuration | 🔴 Haute |
| 1 → 2 | Fichiers mal nommés | Injection Shell | 🟡 Moyenne |
| 2 → 3 | Noms avec espaces | Injection Shell | 🟡 Moyenne |
| 3 → 4 | Fichiers cachés | Sécurité par obscurité | 🟠 Élevée |
| 4 → 5 | Permissions insuffisantes | Contrôle d'accès | 🔴 Haute |
| 5 → 6 | Absence de classification | Contrôle d'accès | 🔴 Haute |
| 6 → 7 | Mauvaises permissions système | Contrôle d'accès | 🔴 Haute |
| 7 → 8 | Logs non protégés | Exposition de données | 🟠 Élevée |
| 8 → 9 | Stockage non chiffré | Cryptographie | 🔴 Haute |
| 9 → 10 | Données sensibles en binaire | Exposition de données | 🟠 Élevée |
| 10 → 11 | Encodage ≠ Chiffrement | Cryptographie faible | 🔴 Haute |
| 11 → 12 | Algorithme faible (ROT13) | Cryptographie faible | 🔴 Haute |
| 12 → 13 | Obscurité par compression | Sécurité par obscurité | 🟡 Moyenne |
| 13 → 14 | Clé SSH sans passphrase | Authentification faible | 🔴 Haute |
| 14 → 15 | Service réseau non chiffré | Transport non sécurisé | 🔴 Haute |
| 15 → 16 | Certificat non validé | PKI / TLS | 🟠 Élevée |
| 16 → 17 | Ports exposés non documentés | Surface d'attaque | 🟠 Élevée |

---

## 🛡️ Recommandations & Solutions

### 1. Gestion des Credentials

```bash
# ❌ Mauvais
echo "password123" > /home/user/readme

# ✅ Bon — utiliser des gestionnaires de secrets
vault kv put secret/myapp password="..." 
```

### 2. Permissions de Fichiers

```bash
# Principe du moindre privilège
chmod 600 fichier_sensible.txt   # Lecture/écriture uniquement par le propriétaire
chmod 700 repertoire_sensible/   # Accès uniquement par le propriétaire
chown root:root fichier_critique # Propriété root
```

### 3. Chiffrement des Données

```bash
# Chiffrer avec GPG
gpg --symmetric --cipher-algo AES256 fichier.txt

# Chiffrer avec OpenSSL
openssl enc -aes-256-cbc -pbkdf2 -in fichier.txt -out fichier.enc
```

### 4. Authentification SSH

```bash
# Générer une clé ED25519 avec passphrase
ssh-keygen -t ed25519 -C "commentaire" -f ~/.ssh/id_ed25519

# Permissions correctes
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

### 5. Sécurisation des Services Réseau

```bash
# Utiliser SSL/TLS pour toutes les communications
openssl s_server -key key.pem -cert cert.pem -port 30001

# Configuration sécurisée du pare-feu
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp -j DROP  # Bloquer tout le reste
```

---

## 🎓 Conclusion

Ce wargame illustre de façon concrète les **vulnérabilités les plus courantes** rencontrées dans les systèmes Linux et les environnements réseau :

- La **sécurité par obscurité** (fichiers cachés, compression multiple) n'est pas une vraie protection
- L'**encodage** (Base64, ROT13) n'est **pas du chiffrement**
- Les **permissions de fichiers** doivent toujours respecter le principe du **moindre privilège**
- Toute communication réseau doit être **chiffrée avec TLS/SSL**
- Les **clés SSH** doivent être protégées par une passphrase et avoir les bonnes permissions

### Compétences acquises

| Domaine | Compétences |
|---------|-------------|
| Linux | Navigation, permissions, recherche de fichiers |
| Cryptographie | Base64, ROT13, OpenSSL, GPG |
| Réseau | SSH, Netcat, Nmap, TLS/SSL |
| Sécurité | Principe du moindre privilège, défense en profondeur |

---

## 📚 Ressources

- [OverTheWire — Bandit](https://overthewire.org/wargames/bandit/)
- [Linux File Permissions](https://linux.die.net/man/1/chmod)
- [OpenSSL Documentation](https://www.openssl.org/docs/)
- [SSH Best Practices](https://infosec.mozilla.org/guidelines/openssh)
- [OWASP Security Cheat Sheets](https://cheatsheetseries.owasp.org/)

---

> **⚠️ Avertissement légal :** Les techniques présentées dans ce rapport sont utilisées dans un cadre légal et éducatif (wargame autorisé). L'application de ces méthodes sur des systèmes sans autorisation explicite est illégale.

---

*Rédigé dans le cadre d'un travail pratique de sécurité informatique — OverTheWire Bandit Wargame*
