# ArtificialInquiries_5 — Subtracting the Machine

Exercice 5 du protocole **Artificial Inquiries** (Vademecum, septembre 2025, bloc *Qualifying*, p. 31-36), transformé en outil numérique dans le cadre du cours *Langages du Web* (Master THYP, Université Paris 8).

Auteure : Hakima Lakab (`lakabhakima45-cmd`)

🔗 **Application en ligne :** https://lakab.alwaysdata.net/response.html (l'adresse GitHub Pages redirige vers elle)

## 1. Description de l'exercice

Quand on parle de nos échanges avec un LLM, on dit spontanément « j'ai demandé à Claude », « l'IA m'a répondu ». L'exercice pose la question : **que reste-t-il si on retire les mots « machine », « IA », « LLM », « Claude » ou même « il » de la description ?**

### Ex5a — A Thought Experiment
1. Choisir **4 interactions** (un message de l'utilisateur + la réponse de la machine) et noter le **titre de la conversation**.
2. Recopier le **début de l'interaction** dans deux bulles : « User » et « LLM ».
3. **Remplacer** les termes habituels par d'autres rôles : l'utilisateur devient « un manager », « un client exigeant »… la machine devient « un conseiller », « Wikipedia », « McKinsey », « un fantôme »…
4. **Évaluer** si ces nouveaux termes décrivent bien l'échange. S'ils sont trop génériques ou répétés, faire **un nouveau tour de soustraction** (jusqu'à 3 tours).

### Ex5b — What Remains After Subtraction
Réflexion écrite sur le **lexique final** :
- Les termes décrivent-ils correctement qui écrit/parle ?
- Certains paraissent-ils étranges (*uncanny*) ? Pourquoi ?
- Le nouveau rôle correspond-il au ton de la réponse ?

## 2. Objectif de l'outil numérique

Remplacer les pages papier par une application web qui permet de :
- saisir les 4 conversations et leurs extraits (bulles User / LLM) ;
- enchaîner les **tours de substitution** pour chaque interaction ;
- conserver l'**historique** des termes essayés (le « lexique ») ;
- rédiger la **réflexion finale** (Ex5b) ;
- **comparer** les lexiques de plusieurs participants.

## 3. Solutions techniques

| Besoin | Solution |
|---|---|
| Stockage des données | **Omeka S** en local (Apache + PHP + MySQL avec XAMPP) |
| Vocabulaire | Vocabulaire **artinq** (`artificial_inquiries.ttl`) : 8 classes et 22 propriétés, espace de noms `https://humanum-p8.fr/omk_artificialinquiries/onto/artinq#` |
| Modèle de données | Diagramme de classes (`diagram_class.md`) traduit en **8 modèles de ressources** Omeka S (`resource-template/`) |
| Communication avec Omeka S | **API REST** d'Omeka S (https://omeka.org/s/docs/developer/api/) |
| Interface CRUD | `response.html` en **HTML / CSS / JavaScript**, publiée avec **GitHub Pages** |
| Authentification | Local (clé API Omeka S), GitHub (jeton d'accès), Google (Google Identity Services) |
| Diagrammes | **Mermaid** |
| Versionnement | **Git / GitHub** |

## 4. Étapes de réalisation

1. ✅ Installer Omeka S en local et vérifier l'accès à l'API.
2. ✅ Tester la bibliothèque omk : lire et créer un item depuis une page HTML.
3. ✅ Créer le vocabulaire **artinq** et l'importer dans Omeka S.
4. ✅ Créer les modèles de ressources correspondant aux classes du diagramme.
5. ✅ Créer des items de test (exemple du vademecum « Birthday celebration dish ideas ») et exporter la base (`omk.sql`).
6. ✅ Créer l'interface CRUD `response.html` et l'activer avec GitHub Pages.
7. ✅ Gérer l'authentification : local, GitHub, Google.
8. ⏳ Authentification CAS.
9. ⏳ Visualisation du lexique.

## 5. Fichiers du dépôt

| Fichier / dossier | Contenu |
|---|---|
| `README.md` | Ce document |
| `response.html` | Interface CRUD de l'exercice (GitHub Pages) |
| `diagram_class.md` | Diagramme de classes Mermaid (aligné sur le vocabulaire artinq) |
| `artificial_inquiries.ttl` | Vocabulaire **artinq** (8 classes, 22 propriétés) |
| `resource-template/` | Les 8 modèles de ressources Omeka S (un fichier JSON par classe) |
| `test-items/` | Page HTML qui crée les items de test dans Omeka S avec la bibliothèque **omk** |
| `omk.sql` | Export de la base de données Omeka S locale |

## 6. Interface CRUD (`response.html`)

**Fonctionnement :**
- 8 onglets, un par classe du vocabulaire (Participants, LLM, Conversations, Interactions, Substitutions, Termes, Évaluations, Réflexions).
- Pour chaque classe : **lister**, **afficher**, **créer**, **modifier** et **supprimer** des items (CRUD) via l'API REST d'Omeka S.
- Les formulaires sont générés automatiquement à partir des **modèles de ressources** `artinq`.
- Les liens entre items (ex. une Interaction → sa Conversation) se choisissent dans des listes, et la fiche d'un item affiche les items qui pointent vers lui.

**Authentification :**

| Méthode | Droits | Principe |
|---|---|---|
| Local (Omeka S) | Lecture + écriture | Email + clé API Omeka S (`key_identity`, `key_credential`) |
| GitHub | Lecture | Jeton d'accès personnel GitHub ; le compte est relié au Participant dont `artinq:compteGithub` correspond |
| Google | Lecture | Google Identity Services (client OAuth créé dans Google Cloud) |
| CAS Paris 8 | — | Non configuré : nécessite l'enregistrement du service auprès de l'université et un serveur de validation |

**Utilisation :**
1. Démarrer XAMPP (Apache + MySQL) : l'Omeka S est installé en local.
2. Ouvrir la page en ligne et indiquer l'adresse de l'API (par défaut `http://localhost/omeka-s/api/`).
3. Se connecter avec une des méthodes.

**Configuration CORS :** pour que la page publiée sur GitHub Pages puisse appeler l'API locale, ces lignes ont été ajoutées au début du fichier `.htaccess` d'Omeka S :

```apache
<IfModule mod_headers.c>
    Header always set Access-Control-Allow-Origin "*"
    Header always set Access-Control-Allow-Methods "GET, POST, PUT, PATCH, DELETE, OPTIONS"
    Header always set Access-Control-Allow-Headers "Content-Type"
</IfModule>
RewriteCond %{REQUEST_METHOD} OPTIONS
RewriteRule ^(.*)$ $1 [R=200,L]
```

## 7. Mode d'emploi (version de décembre 2026)

### Avant de commencer
1. **Se connecter** avec Omeka S (clé API), Google, GitHub ou le CAS Paris 8. La page retrouve le **participant** correspondant (`foaf:account` + `foaf:accountServiceHomepage`) ou le crée s'il n'existe pas.
2. **Choisir ou créer une enquête** (`artinq:Enquete`, reliée au participant par `artinq:hasParticipant`). On peut aussi mener l'enquête pour une autre personne en choisissant son participant.
3. La liste des **exercices de l'enquête** s'affiche dans l'ordre du vademecum (1, 2.a, 2.b … 13), avec l'état « fait / à faire », l'exercice **en cours** et les exercices **liés** (`dcterms:relation`). Le bouton « Ouvrir » transmet l'enquête, le participant et la langue (`?enquete=…&participant=…&lang=…`).

### Trois modes
- **✍️ Faire l'exercice (mode guidé)** : 5 étapes courtes avec une barre de progression : 1. Conversation (et l'IA utilisée, sur le même écran) → 2. Échange → 3. Soustraction (on clique sur une idée ou on tape un mot ; « ✓ Je garde ces mots » ou « ↻ Essayer d'autres mots », 3 tours au maximum) → 4. Évaluation (on coche seulement ce qui est vrai pour les 2 mots gardés) → 5. Réflexion, puis le bilan. Les « pourquoi » sont facultatifs. Les titres, les numéros, la date et le participant sont remplis automatiquement ; un nouveau mot rejoint tout seul la liste commune des termes.
- Le **participant** garde le titre du modèle commun (« identifiant - service ») et reçoit aussi son **nom** (`foaf:name`), affiché partout à la place de l'identifiant.
- **🗂 Mes données** : le CRUD par classe. Chacun ne voit que **ses propres** éléments et ne peut modifier ou supprimer que ceux-là (chaque item créé porte `dcterms:creator` → le participant). Les listes communes (participants, LLM, termes) sont visibles par tous.
- **🔎 Vocabulaire proche** : les personnes qui utilisent les mêmes termes dans leurs soustractions, sans afficher leurs textes, avec un lien de contact quand il existe (compte GitHub).

### Aides à la saisie
- Chaque case a un **type contrôlé** (nombre, date, oui/non, liste, texte limité) et une **explication**.
- **Autocomplétion** sur les listes communes (LLM, termes) avec **création automatique** de l'item s'il n'existe pas encore ; le participant doit exister.
- **Dictée orale** (bouton 🎤) pour les textes libres (Chrome, Edge, Safari).
- Une **fenêtre d'attente** s'affiche pendant les traitements longs.
- Boutons **Concepts** (définition de chaque notion) et **Documentation** (liens) en haut de la page.
- Interface en **français, anglais** (termes du vademecum) **et espagnol**.

### Concepts
| Concept | Classe | Rôle |
|---|---|---|
| Enquête | `artinq:Enquete` | Dossier d'une personne pour une session, qui regroupe ses exercices |
| Participant | `artinq:Participant` | La personne enquêtée (compte + service de connexion) |
| Exercice | `artinq:Exercice` | Un exercice du vademecum (ici le 5) |
| Passation | `artinq:Passation` | Marque un exercice comme fait : `dcterms:isPartOf` → enquête, `artinq:porteSur` → exercice |
| LLM | `artinq:LLM` | L'IA utilisée (liste commune) |
| Conversation | `artinq:Conversation` | Une des 4 conversations avec l'IA |
| Échange | `artinq:Echange` | Bulle User + bulle LLM tirées d'une conversation |
| Terme | `artinq:Terme` | Mot de remplacement pour l'utilisateur ou l'IA (lexique commun) |
| Substitution | `artinq:Substitution` | Un tour de soustraction (3 au maximum) |
| Évaluation | `artinq:Evaluation` | Jugement sur un terme : adéquat, étrange, adapté au ton |
| Réflexion | `artinq:Reflexion` | Texte final (Ex5b) |

### Hébergement
Le serveur de l'Omeka commun n'envoie pas d'en-tête CORS : la page est hébergée sur **alwaysdata** avec `proxy.php` (relais vers l'API), `cas.php`, `github.php` et `google.php` (validation des connexions côté serveur).

## 8. Utilisation de l'IA

Ce travail a été réalisé avec l'aide de l'IA générative **Claude** (Anthropic, modèle Claude Opus 5.5), utilisée pour m'accompagner dans l'installation, la rédaction et la préparation des fichiers. J'ai moi-même installé et configuré Omeka S, importé le vocabulaire et les modèles, créé et vérifié les items de test, configuré GitHub Pages et l'authentification Google, testé l'interface, puis mis le travail en ligne.
