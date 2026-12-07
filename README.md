# 🎯 Agent Prospector

**Trouve des entreprises, vérifie leurs emails, contacte-les (email + téléphone) et décroche des rendez-vous, depuis un seul outil qui tourne sur ton PC.**

Agent Prospector s'installe en une commande avec Docker. Tes données (contacts, campagnes, clés API) restent **chez toi**, dans un volume local.

[![Dernière release](https://img.shields.io/github/v/release/Ratonpeureu/Agent_Prospector?label=release)](https://github.com/Ratonpeureu/Agent_Prospector/releases/latest)
![Plateforme](https://img.shields.io/badge/Windows%20%7C%20macOS%20%7C%20Linux-Docker-2496ED)
![Langue](https://img.shields.io/badge/interface-fran%C3%A7ais-blue)

---

## Sommaire

1. [Ce que fait l'outil](#-ce-que-fait-loutil)
2. [Installation en 3 minutes](#-installation-en-3-minutes)
3. [Premier lancement](#-premier-lancement)
4. [Configuration des services](#-configuration-des-services)
5. [Utilisation au quotidien](#-utilisation-au-quotidien)
6. [Mise à jour](#-mise-à-jour)
7. [Sauvegarde et restauration](#-sauvegarde-et-restauration)
8. [Mode multi-agents (hub)](#-mode-multi-agents-hub)
9. [Réglages avancés](#-réglages-avancés)
10. [Dépannage](#-dépannage)
11. [Sécurité et conformité](#-sécurité-et-conformité)
12. [Désinstallation](#-désinstallation)

---

## ✨ Ce que fait l'outil

| Module | À quoi ça sert |
|---|---|
| **Prospection** | Interroge plusieurs sources en parallèle (OpenStreetMap, Wikidata, GLEIF, registres FR/UK, Banque mondiale, TED, web, Common Crawl…) par secteur, pays, ville. |
| **Recherche IA** | Un agent construit un dossier **sourcé** sur une entreprise : fiche, contacts, organigramme, relations, approche conseillée. Rien n'est inventé, les homonymes sont écartés. |
| **Enrichissement** | Retrouve le site web, lit les pages contact/équipe, déduit les emails des décideurs (confirmés par SMTP). |
| **Vérification d'emails** | Syntaxe, domaine jetable, MX, test SMTP, catch-all, doublons, blacklist. Export Excel propre. |
| **Campagnes email** | Séquences + relances automatiques, spintax, variables, pièces jointes, montée en charge, réchauffement des boîtes. |
| **Réponses IA** | Classement des réponses, brouillons prêts à envoyer, prise de rendez-vous via Cal.com. |
| **Téléphones** | Numéros normalisés et scorés, liste rouge (DNC), campagnes d'appel avec poste d'appel, script IA et connecteurs (Twilio, Aircall, HubSpot, Pipedrive…). |
| **Réseau multi-agents** | Un PC administrateur distribue des lots de prospects à plusieurs agents, sans doublons. |

---

## 🚀 Installation en 3 minutes

### Prérequis

- **Docker** avec Compose v2
  - Windows / macOS : [Docker Desktop](https://www.docker.com/products/docker-desktop/)
  - Linux : [Docker Engine](https://docs.docker.com/engine/install/) + plugin `docker compose`
- 4 Go de RAM libres, 2 Go d'espace disque
- Une connexion Internet (téléchargement de l'image + vérification de licence)
- Une **clé de licence** (administrateur, agent ou essai de 3 jours)

> ℹ️ L'image est publiée en **linux/amd64**. Sur Mac Apple Silicon (M1/M2/M3), elle fonctionne via l'émulation de Docker Desktop (un peu plus lente au démarrage).

### 1. Télécharger

Va sur la page [**Releases**](https://github.com/Ratonpeureu/Agent_Prospector/releases/latest) et télécharge `agent-prospector-vX.Y.Z.zip`. Décompresse-le dans un dossier **dédié** (par exemple `C:\AgentProspector` ou `~/agent-prospector`).

Le dossier contient :

```
docker-compose.yml   ← configuration (image + version déjà fixées)
install.bat          ← Windows
install.command      ← macOS (double-clic)
install.sh           ← Linux / macOS (terminal)
```

### 2. Lancer l'installateur

**Windows**
1. Démarre **Docker Desktop** et attends qu'il affiche « running ».
2. Double-clique sur `install.bat`.

**macOS**
1. Démarre Docker Desktop.
2. Double-clique sur `install.command`.
   Si macOS refuse : clic droit → **Ouvrir**, ou dans un terminal : `chmod +x install.command install.sh`.

**Linux**
```bash
chmod +x install.sh
./install.sh
```

L'installateur :
1. vérifie que Docker tourne,
2. télécharge l'image (`docker compose pull`),
3. démarre les conteneurs (`docker compose up -d`),
4. attend que l'application réponde sur `/health`,
5. **affiche et ouvre le lien d'accès** :

```
http://localhost:3000/#key=XXXXXXXXXXXXXXXXXXXXXXXX
```

> 🔑 Ce lien contient la **clé d'accès unique** de ton installation. Le navigateur la mémorise puis la retire de la barre d'adresse. Garde le lien pour te reconnecter depuis un autre navigateur.

### Installation manuelle (équivalent)

```bash
cd agent-prospector
docker compose pull
docker compose up -d
docker compose exec -T api cat /data/api_key     # affiche ta clé d'accès
```
Puis ouvre `http://localhost:3000/#key=<la clé>`.

---

## 🧭 Premier lancement

1. **Activation de la licence** : colle ta clé (`XXX-XXXXX-XXXXX-XXXXX-XXXXX`).
   - *Administrateur* : accès complet, peut créer des clés agents et gérer le réseau.
   - *Agent* : se connecte automatiquement au hub de ton administrateur.
   - *Essai* : 3 jours.
   La licence est liée à **cette installation** et revérifiée en ligne toutes les 24 h.
2. **Écran de bienvenue** : 5 questions (profil, objectif, pays principal, équipe). Elles servent à choisir les meilleures sources pour ton pays.
3. **Guide « Démarrer »** : il te mène service par service (où cliquer, quelle clé copier, où la coller). Les étapes **Essentielles** sont :
   - ton email de contact,
   - la vérification d'emails (domaine HELO / MAIL FROM),
   - la clé IA (Groq),
   - la connexion d'une boîte d'envoi.

---

## 🔧 Configuration des services

| Service | Rôle | Obligatoire | Coût |
|---|---|:-:|---|
| **Groq** (clé `gsk_…`) | IA : emails, réponses, fiche de marque, Recherche IA | ✅ | Offre gratuite |
| **Boîte email** (Gmail / Outlook / IMAP) | Envoi des campagnes, lecture des réponses | ✅ | Gratuit |
| **Port 25 sortant** | Test SMTP des emails (statut « Valide ») | ✅ recommandé | Selon hébergeur |
| **Brave Search API** | Recherche web fiable pour la Recherche IA | Recommandé | Gratuit / très bas |
| **Cal.com** | Créneaux libres et prise de rendez-vous par l'IA | Recommandé | Gratuit |
| **URL publique** | Suivi des ouvertures/clics, lien de désinscription | Recommandé | — |
| **NetBird** | Réseau privé administrateur ↔ agents | Mode multi-agents | Selon offre |
| Companies House, INSEE, GitHub | Sources supplémentaires | Optionnel | Gratuit |

### Gmail : mot de passe d'application
1. Active la validation en 2 étapes sur ton compte Google.
2. Crée un mot de passe d'application : <https://myaccount.google.com/apppasswords>.
3. *Comptes email → Connecter un compte → Gmail* : saisis ton adresse et ce code de 16 caractères (**pas** ton mot de passe habituel).

### Microsoft 365 / Outlook
Utilise un mot de passe d'application. Pour une adresse professionnelle, ton administrateur doit autoriser **SMTP AUTH** et **IMAP**.

### Tester le port 25
*Configuration → Diagnostics → Tester le port 25.* Si tout est rouge, ton hébergeur ou FAI bloque le port : l'outil fonctionne mais marquera beaucoup d'emails « Inconnu » au lieu de « Valide ».

---

## 📅 Utilisation au quotidien

Le parcours recommandé :

```
Prospection → Entreprises → Contacts (vérifiés) → Campagne → Réponses → Rendez-vous
```

1. **Prospection** : choisis secteurs + pays (+ ville) → *Lancer*.
2. Les **tâches** tournent **en arrière-plan sur le serveur** : tu peux fermer l'onglet. Elles sont listées dans *Tâches*.
3. En cas d'arrêt (redémarrage, erreur), **Reprendre** repart du dernier point d'avancement enregistré.
4. **Contacts** : filtre sur `Valide`, puis ajoute-les à une **campagne**.
5. **Campagne** : écris (ou génère) la séquence, choisis la boîte d'envoi, le planning, puis *Lancer*.
6. **Réponses** : valide les brouillons IA, décroche les rendez-vous.

Bonnes pratiques de délivrabilité :
- n'écris qu'aux adresses **Valide** au début ;
- démarre à 20-30 emails/jour/boîte et garde la **montée en charge lente** ;
- **réchauffe** les boîtes neuves 2 à 3 semaines (2 boîtes minimum avec le même tag) ;
- garde le lien de désinscription activé.

La documentation complète est intégrée à l'application (menu **Documentation**).

---

## ⬆️ Mise à jour

Chaque release contient un `docker-compose.yml` **épinglé sur une version précise**.

1. Télécharge le zip de la nouvelle release.
2. Remplace **uniquement** `docker-compose.yml` dans ton dossier d'installation (ou décompresse par-dessus).
3. Relance :
   ```bash
   docker compose pull
   docker compose up -d
   ```

Tes données sont dans des volumes Docker : elles sont **conservées**. Les nouvelles colonnes de base de données sont ajoutées automatiquement au démarrage.

Pour revenir à une ancienne version : remets l'ancien `docker-compose.yml` et relance `docker compose up -d`.

---

## 💾 Sauvegarde et restauration

Toutes les données vivent dans le volume `agent-prospector_appdata` (base SQLite, fichiers exportés, clé d'accès, licence, journaux).

**Sauvegarde**
```bash
docker compose down
docker run --rm -v agent-prospector_appdata:/data -v "$PWD":/backup alpine \
  tar czf /backup/appdata-$(date +%F).tgz -C /data .
docker compose up -d
```

**Restauration**
```bash
docker compose down
docker run --rm -v agent-prospector_appdata:/data -v "$PWD":/backup alpine \
  sh -c "rm -rf /data/* && tar xzf /backup/appdata-AAAA-MM-JJ.tgz -C /data"
docker compose up -d
```

> Sous Windows PowerShell, remplace `"$PWD"` par `${PWD}` et `$(date +%F)` par une date écrite à la main.
> Garde une copie de `/data/api_key` et `/data/licence.json` : sans eux, il faudra réactiver la licence.

---

## 🌐 Mode multi-agents (hub)

Un PC **administrateur** (licence complète) pilote plusieurs PC **agents** :

- les contacts et numéros sont **réservés** de façon atomique : deux agents ne contactent jamais le même prospect ;
- l'admin dépose des prospects dans un **pool** et distribue des **lots** à chaque agent ;
- la blacklist et la liste rouge sont **partagées** ;
- quotas journaliers et objectifs par agent, classement et supervision en direct.

Mise en place :
1. **Administrateur** : *Configuration → Réseau* → colle une clé NetBird « reusable ». Puis *Administration réseau → Clés agents → Générer la clé*.
2. **Agent** : installe l'outil, active la **clé agent** reçue, colle la même clé NetBird. La connexion au hub est automatique.

> Le conteneur NetBird reste en attente (c'est normal) tant qu'aucune clé n'est enregistrée.

---

## ⚙️ Réglages avancés

### Variables d'environnement de l'installateur

| Variable | Défaut | Effet |
|---|---|---|
| `PORT` | `3000` | Port local d'accès à l'interface |
| `BIND` | `127.0.0.1` | Interface d'écoute. `0.0.0.0` = accessible depuis le réseau local |

Exemples :
```bash
PORT=3010 ./install.sh                          # Linux / macOS
PORT=3010 BIND=0.0.0.0 docker compose up -d
```
```bat
set PORT=3010
install.bat
```

> ⚠️ Si tu exposes l'outil sur un réseau (`BIND=0.0.0.0`), place-le derrière un reverse proxy **HTTPS** (Caddy, Nginx, Traefik). L'accès est protégé par la clé, mais le trafic doit être chiffré.

### Architecture

```
┌──────────────── Docker ────────────────┐
│  netbird  (réseau privé, expose :PORT) │
│     ▲ network_mode: service:netbird    │
│  api      (backend + interface, :8000) │
└──────────────┬─────────────────────────┘
               │ volume appdata  → /data
               ▼
   prospect.db · exports/ · imports/ · logs/ · api_key · licence.json
```

- Base : **SQLite** (mode WAL) dans `/data/prospect.db`.
- Journaux : `/data/logs/app.log` (consultables dans l'application, page **Journal**).

---

## 🩺 Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| « Docker n'est pas accessible » | Docker Desktop fermé | Ouvre Docker Desktop, attends « running », relance l'installateur. |
| `denied` / `unauthorized` au `pull` | Image privée | `docker login ghcr.io` avec un jeton `read:packages`, ou demande que le package soit public. |
| Port 3000 déjà utilisé | Autre application | `PORT=3010` (voir plus haut). |
| « L'application ne répond pas » | Démarrage lent / erreur | `docker compose logs -f api`. Sur Mac M1, le premier démarrage peut prendre 1-2 min. |
| Page « Accès protégé » | Clé absente du navigateur | `docker compose exec -T api cat /data/api_key` puis ouvre `http://localhost:3000/#key=<clé>`. |
| « Licence requise » / « Horloge incohérente » | Heure du PC fausse, ou pas d'Internet depuis > 24 h | Corrige l'heure, connecte-toi, puis *Vérifier à nouveau ma licence*. |
| Beaucoup d'emails « Inconnu » | Port 25 sortant bloqué | *Configuration → Tester le port 25*. Demande l'ouverture à ton hébergeur / FAI. |
| Tâche en **Erreur** `database is locked` | SQLite verrouillée (versions anciennes) | Mets à jour vers la dernière release, puis **Reprendre** : la tâche repart de son dernier point. |
| Source en erreur `NameError` dans le Journal | Bug de version | Mets à jour. Relance ensuite une recherche sur cette source seule. |
| Conteneur `netbird` « en attente » | Aucune clé NetBird enregistrée | Normal en mode autonome. À renseigner seulement pour le multi-agents. |
| Recherche web très limitée | DuckDuckGo bloque | Ajoute une clé **Brave Search**. |

Commandes utiles :
```bash
docker compose ps                    # état des conteneurs
docker compose logs -f api           # journal en direct
docker compose restart api           # redémarrer le backend
docker compose exec api ls /data     # contenu du volume
```

En ouvrant une issue, joins : la version, l'OS, la sortie de `docker compose logs --tail 200 api` et une capture de la page **Journal** (filtre « Erreurs seulement »).

---

## 🔒 Sécurité et conformité

- **Données locales** : base, mots de passe de boîtes email (chiffrés Fernet, clé dans le volume), fichiers exportés restent sur ta machine.
- **Clé d'accès** unique par installation, jamais partagée entre installations.
- **Vérification de licence** : seul l'identifiant d'installation, la clé et la version sont envoyés au serveur de licences.
- **Sources** : uniquement des sources publiques / ouvertes. L'agent de recherche n'affiche que des informations qui apparaissent dans une source réelle.
- **Prospection commerciale** : respecte la réglementation de ton pays (RGPD / droit d'opposition, consentement, mentions obligatoires, listes d'opposition téléphonique). L'outil fournit blacklist, désinscription en un clic et liste rouge, mais **la responsabilité de l'usage t'appartient**.

---

## 🗑️ Désinstallation

```bash
docker compose down            # arrête, conserve les données
docker compose down -v         # arrête ET SUPPRIME toutes les données (irréversible)
```
Supprime ensuite le dossier d'installation. Pense à libérer ta licence auprès de ton administrateur si tu changes de PC.

---

## 📬 Contact

- Bugs et demandes : [Issues](https://github.com/Ratonpeureu/Agent_Prospector/issues)
- Éditeur : **Nagora SARL**, développé par Gora Mak Sow
