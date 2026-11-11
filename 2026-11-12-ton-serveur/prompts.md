# Installe ton premier serveur

**École Noésia · live du jeudi 12 novembre 2026 · Brice Gachadoat**

Un serveur loué au mois (un VPS) reste allumé quand ton ordinateur dort : Claude Code y continue
son travail, et n8n y reçoit tes webhooks à toute heure.

Tu n'as pas besoin de connaître les commandes. Tu décris ce que tu veux à Claude Code, il
t'explique ce qu'il va faire, tu valides, puis il le fait et il vérifie. Ce qui reste à toi, ce
sont les décisions et la vérification.

**Avant de commencer**

> Testé de bout en bout le 11 novembre 2026 sur un serveur Hostinger neuf (1 cœur, 4 Go, Ubuntu
> 26.04), étapes 0 à 7 et chemin A. Le chemin B (Coolify) n'a pas été testé.

- Un serveur neuf sous Ubuntu LTS (26.04, proposé par défaut chez Hostinger en novembre 2026, ou
  24.04), avec 4 Go de mémoire au minimum. Nos 4 Go ont suffi pour tout le chemin A (Docker, Caddy,
  n8n, code-server) ; prends 8 Go si tu ajoutes Coolify ou d'autres outils. Jamais un serveur qui porte déjà le travail
  d'un client.
- Un abonnement Claude Pro ou Max : Claude Code n'est pas inclus dans le plan gratuit.
- À la commande chez l'hébergeur, ne coche aucune « fonctionnalité supplémentaire » : un
  gestionnaire Docker préinstallé ferait à la place de Claude ce que tu vas lui demander. Choisis un
  mot de passe root long, et garde-le dans ton gestionnaire de mots de passe.
- Garde ouverte, dans un onglet, la console web de ton hébergeur. Si un réglage du pare-feu ou de
  SSH te ferme la porte, c'est par là que tu rentres.
- Pour le HTTPS, il te faut un nom de domaine. Chaque outil aura son sous-domaine
  (code.mondomaine.fr, n8n.mondomaine.fr) : Claude te dit quels enregistrements DNS créer chez
  ton registraire, et tu les crées toi-même. Dans les phrases ci-dessous, remplace
  `mondomaine.fr` par ton domaine.
- Un mot de passe ou une clé ne s'affiche jamais dans la conversation : Claude te dit dans quel
  fichier il l'a rangé, et tu l'ouvres toi-même.

## Les portes d'entrée de ton serveur

Un serveur n'a ni écran ni souris. Voici les façons de lui parler, de la plus basique à la plus
confortable :

- **La console web de ton hébergeur** : un terminal dans ta page client. C'est la porte de
  secours, elle marche même quand SSH ne répond plus.
- **Un terminal SSH** : PowerShell ou le Terminal sur ton ordinateur, Termius sur ton téléphone.
- **VS Code avec l'extension Remote - SSH** : tu ouvres les dossiers du serveur dans ton VS Code
  comme s'ils étaient sur ton ordinateur ([doc](https://code.visualstudio.com/docs/remote/ssh)).
- **code-server** : VS Code dans un onglet de navigateur, sur ton propre domaine, depuis
  n'importe quel appareil et sans rien installer. C'est ce que j'utilise tous les jours, et c'est
  le chemin A plus bas.
- **Coolify** : un tableau de bord web pour déployer et surveiller tes applications, tes bases
  de données et des services prêts à l'emploi (n8n compris), sans passer par le terminal. C'est
  le chemin B plus bas.
- **Remote Control** : tu reprends depuis l'application Claude de ton téléphone, ou depuis
  claude.ai/code, une session Claude Code qui tourne sur le serveur
  ([doc](https://code.claude.com/docs/en/remote-control)).

## 0. Brancher Claude Code sur le serveur

Ces commandes, tu les tapes toi-même dans le terminal de ton ordinateur. Remplace `ADRESSE_IP`
par l'adresse que ton hébergeur t'a donnée.

```text
ssh root@ADRESSE_IP
```

Une fois connecté au serveur :

```text
curl -fsSL https://claude.ai/install.sh | bash
claude
```

Le serveur n'a pas de navigateur. Appuie sur la touche `c` pour copier le lien de connexion,
ouvre-le sur ton ordinateur, et si un code s'affiche, recolle-le dans le terminal.

À la première connexion, SSH te demande si tu fais confiance au serveur : réponds `yes`. Ton mot
de passe ne s'affiche pas quand tu le tapes, c'est normal.

Si `claude` n'est pas trouvé juste après l'installation (c'est le cas en root), l'installeur
affiche dans ses « Setup notes » la ligne à taper. La voici, puis relance `claude` :

```text
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

## 1. L'état des lieux, sans rien toucher

```text
Fais l'état des lieux de ce serveur : système et version, mémoire, disque, ports ouverts, services qui tournent, utilisateurs, et ce qu'il faudrait sécuriser en priorité. Ne modifie rien. N'écris jamais l'adresse IP publique du serveur dans tes réponses. Explique-moi chaque point en français simple.
```

**Bon à savoir : Claude Code démarre en mode auto.** Il lance ses commandes sans te demander, avec
un contrôle de sécurité en arrière-plan ; une limite écrite comme « Ne modifie rien » est respectée.
`Shift+Tab` le fait passer en mode manuel (« manual mode on ») : chaque commande attend alors ton
accord. Passe en manuel pour toucher à SSH (étape 3), puis repasse en auto
([doc](https://code.claude.com/docs/en/permission-modes)).

## 2. Ton utilisateur et ta clé

Travailler en root, c'est travailler avec tous les droits, tout le temps. On crée d'abord ton
utilisateur à toi.

```text
Crée-moi un utilisateur avec les droits sudo (demande-moi d'abord le nom que je veux), pour que je n'aie plus à travailler en root. Donne-lui sudo sans mot de passe, de façon permanente, dans un fichier à part que tu vérifies, pour que Claude Code puisse travailler avec lui. Guide-moi pour créer une clé SSH sur mon ordinateur (je suis sous [Windows / Mac]) et pour l'ajouter à ce nouvel utilisateur. Ne touche pas encore aux réglages de SSH : on vérifie d'abord que la clé marche.
```

**Pourquoi « sudo sans mot de passe »** : une fois Claude Code lancé avec ton utilisateur, chaque
réglage du système passe par `sudo`, et Claude ne peut pas taper ton mot de passe : sans ce
réglage, il s'arrête net. C'est un choix : quelqu'un qui volerait ta clé SSH deviendrait root sans
autre barrière. Il est écrit dans ton carnet, avec la façon de l'annuler. Si ton ordinateur te
propose d'écraser une clé SSH existante, réponds `n` et garde-la.

Puis, **dans une nouvelle fenêtre** de ton terminal, connecte-toi avec ton utilisateur
(`ssh tonnom@ADRESSE_IP`). Si ça marche sans mot de passe, installe Claude Code pour ton
utilisateur (les commandes de l'étape 0, et la ligne de l'installeur si besoin) : Claude Code
s'installe dans le dossier de chaque utilisateur, et la connexion au compte se refait. À partir
d'ici, tout se fait avec lui ; garde la fenêtre root ouverte sans rien y taper, c'est ton filet.

Puis le carnet d'entretien, que Claude tiendra à chaque intervention :

```text
Crée un fichier REGISTRE.md dans mon dossier personnel, sous forme de tableau : la date, quoi, pourquoi, et comment le relancer ou l'annuler. Première ligne : ce qu'on vient de faire, mon utilisateur, son sudo sans mot de passe et ma clé SSH. À chaque installation ou réglage sur ce serveur, ajoute-y une ligne. Ajoute dans ~/.claude/CLAUDE.md : « Lis ~/REGISTRE.md avant toute intervention sur ce serveur, et mets-le à jour après. »
```

## 3. Sécuriser

```text
Sécurise ce serveur, une étape à la fois, en m'expliquant chacune avant de la lancer : 1. SSH : connexion par clé uniquement, plus de mot de passe, root interdit. Vérifie la configuration réellement appliquée par SSH, pas seulement les fichiers : un fichier ajouté par l'hébergeur peut réactiver les mots de passe. 2. Pare-feu : n'ouvre que SSH, HTTP et HTTPS. 3. fail2ban contre les tentatives de connexion répétées. 4. Mises à jour de sécurité automatiques. 5. Une fois que tout marche avec mon utilisateur, supprime l'installation de Claude Code de root et sa configuration, en suivant la doc officielle. Avant de recharger SSH, demande-moi de tester une connexion dans une NOUVELLE fenêtre avant de fermer celle-ci. Note chaque étape dans REGISTRE.md.
```

Avant chaque oui : qu'est-ce qui change ? comment je reviens en arrière ? qu'est-ce que je vérifie
après ? Si l'explication de Claude ne répond pas à l'une des trois, pose-la-lui.

**Bon à savoir : si tu prends le chemin B (Coolify), dis-le à Claude avant cette étape.**
Coolify se connecte au serveur en root avec une clé. Remplace la ligne 1 par :

```text
1. SSH : connexion par clé uniquement, plus de mot de passe. Garde root autorisé par clé seulement (prohibit-password), parce que je vais installer Coolify et qu'il en a besoin.
```

Si ça coince :

```text
Je n'arrive plus à me connecter en SSH. Je suis passé par la console web de mon hébergeur : trouve ce qui bloque et répare-le, sans rien rouvrir d'autre.
```

## 4. Docker

Si tu prends le chemin B, saute cette étape : le script d'installation de Coolify s'occupe de
Docker.

```text
Installe Docker et Docker Compose depuis le dépôt officiel de Docker, comme le décrit sa documentation pour Ubuntu (pas le script de commodité, que Docker réserve aux tests). Vérifie avec un conteneur de test, puis supprime-le. Règle pour la suite : chaque conteneur n'écoute que sur 127.0.0.1, jamais directement sur internet. Note-la dans REGISTRE.md.
```

**Bon à savoir : un port publié par Docker passe à travers le pare-feu ufw.** La documentation de
Docker l'écrit en toutes lettres : le trafic d'un conteneur est dérouté avant d'atteindre les
règles du pare-feu. La parade, c'est que chaque conteneur n'écoute que sur le serveur lui-même
(127.0.0.1), et que ce soit le reverse proxy qui le publie en HTTPS.

```text
Vérifie qu'aucun conteneur ne publie de port directement sur internet. Puis donne-moi une commande à lancer depuis mon ordinateur ([Windows : PowerShell / Mac : Terminal]) pour vérifier de l'extérieur quels ports répondent vraiment. Utilise mon nom de domaine, pas l'adresse IP.
```

## 5. Choisis ton chemin

- **Chemin A, à la main avec Caddy** (c'est le mien) : Caddy reçoit tout le trafic web, ajoute le
  HTTPS tout seul et envoie chaque sous-domaine vers le bon outil. Tout passe par Claude Code.
- **Chemin B, avec Coolify** : un tableau de bord web installe, publie et surveille tes
  applications. Moins de terminal, plus de clics.

Ne mélange pas les deux sur le même serveur : Coolify installe son propre reverse proxy sur les
ports 80 et 443, et un Caddy à côté entrerait en conflit avec lui.

## Chemin A : Caddy, code-server et n8n

### A1. Caddy, le reverse proxy

```text
Installe Caddy depuis son dépôt officiel. Il servira de reverse proxy : chaque outil aura son sous-domaine de mondomaine.fr, en HTTPS automatique. Dis-moi quels enregistrements DNS créer chez mon registraire, attends que je te confirme qu'ils sont en place, et vérifie qu'ils pointent bien vers ce serveur. Note-le dans REGISTRE.md.
```

Caddy obtient le certificat HTTPS tout seul, à deux conditions : le sous-domaine pointe vers ton
serveur, et les ports 80 et 443 sont ouverts.

### A2. code-server : parler à Claude Code depuis ton navigateur

```text
Installe code-server avec son script officiel (montre-moi d'abord ce qu'il va faire avec --dry-run), en service qui démarre tout seul pour mon utilisateur. Il doit écouter uniquement sur 127.0.0.1, avec un mot de passe long et unique. Publie-le en HTTPS sur code.mondomaine.fr à travers Caddy. Ne m'affiche pas le mot de passe : dis-moi dans quel fichier il se trouve. Note-le dans REGISTRE.md.
```

Ouvre ensuite `https://code.mondomaine.fr`, entre le mot de passe, ouvre le terminal (menu
Terminal, puis New Terminal) et tape `claude`. Tu parles à Claude Code sur ton serveur depuis
n'importe quel navigateur, téléphone compris.

**Bon à savoir** : la documentation de code-server l'écrit en gras, il ne faut jamais l'exposer
directement sur internet sans authentification ni chiffrement, sinon quelqu'un peut prendre le
contrôle de ta machine par le terminal. Ce mot de passe ouvre ton serveur entier : traite-le
comme celui de ta banque : avec le sudo sans mot de passe de l'étape 2, il vaut un accès root depuis
internet. fail2ban ne surveille pas code-server : seule sa limite intégrée (quelques essais par
minute) freine les essais en série. Et il ne se met pas à jour tout seul : c'est l'étape 7.

Si tu préfères ne rien publier sur internet :

```text
Je ne veux pas publier code-server sur internet. Propose-moi d'y accéder par un tunnel SSH depuis mon ordinateur, et explique-moi la commande.
```

### A3. n8n

```text
Installe n8n avec Docker Compose en suivant sa documentation officielle, mais derrière Caddy : sans le Traefik de leur exemple, avec le port lié à 127.0.0.1, sur n8n.mondomaine.fr en HTTPS. Les données doivent survivre à un redémarrage. Préviens-moi dès que l'interface répond : je crée mon compte tout de suite, car le premier qui ouvre la page en devient propriétaire. Note tout dans REGISTRE.md.
```

🔴 **Crée ton compte n8n dès que l'interface répond.** Au premier lancement, n8n affiche un écran de
création du compte propriétaire, et le premier qui l'ouvre le devient
([doc](https://docs.n8n.io/hosting/configuration/user-management-self-hosted/)). Ton certificat
HTTPS rend le nom de ton sous-domaine public en quelques minutes : n'attends pas.

L'exemple officiel de n8n embarque Traefik, un autre reverse proxy. Avec Caddy déjà en place, les
deux se disputeraient les ports 80 et 443 : c'est pour ça qu'on le retire.

### A4. Un nouvel outil open source

```text
Je voudrais [ce dont j'ai besoin]. Cherche sur GitHub des outils open source qui le font, compare-m'en trois (activité du projet, dernière mise à jour, licence, ressources nécessaires), et recommande-m'en un. Ne l'installe qu'après mon accord, en Docker, derrière Caddy, sur son propre sous-domaine.
```

## Chemin B : Coolify

⚠️ **Non testé lors de notre répétition du 11 novembre 2026** (sur Ubuntu 26.04, alors que la
documentation de Coolify cite 20.04, 22.04 et 24.04 en exemple). Si tu prends ce chemin, une
Ubuntu 24.04 est le choix le plus sûr.

Coolify demande au minimum 2 cœurs, 2 Go de mémoire et 10 Go de disque, et plus dès que tes
applications tournent à côté. Sa documentation conseille un serveur neuf.

### B1. L'installation

```text
Je veux installer Coolify sur ce serveur neuf. Lis d'abord sa documentation d'installation, puis vérifie les prérequis : ressources, version d'Ubuntu, et SSH en root par clé uniquement (prohibit-password), dont Coolify a besoin. Lance ensuite le script officiel et préviens-moi dès que le tableau de bord répond.
```

🔴 **Crée ton compte administrateur dès la fin de l'installation.** La documentation de Coolify
prévient que la première personne qui arrive sur la page d'inscription peut devenir
administrateur, et obtenir ainsi un accès root à ton serveur.

### B2. Le pare-feu

La documentation de Coolify conseille le pare-feu de ton hébergeur : il bloque le trafic avant
qu'il n'atteigne le serveur.

```text
Aide-moi à régler le pare-feu de mon hébergeur pour Coolify : 22, 80 et 443, plus 8000, 6001 et 6002 tant que le tableau de bord n'a pas son domaine. Donne-moi les règles exactes à saisir, et ne retire jamais la règle SSH.
```

### B3. Le tableau de bord sur ton domaine

```text
Guide-moi pour mettre le tableau de bord de Coolify sur coolify.mondomaine.fr en HTTPS. Quand il répond, aide-moi à fermer les ports 8000, 6001 et 6002, devenus inutiles.
```

### B4. La clé à mettre à l'abri, et les sauvegardes

Coolify chiffre ses secrets avec une clé, `APP_KEY`. Sans elle, une sauvegarde restaurée ne sait
plus lire tes mots de passe.

```text
Donne-moi la commande que je lancerai moi-même, dans un autre terminal, pour copier l'APP_KEY de Coolify dans mon gestionnaire de mots de passe. Ne l'affiche pas ici. Puis guide-moi pour activer la sauvegarde quotidienne de Coolify vers un endroit qui n'est pas ce serveur.
```

**Bon à savoir** : la sauvegarde de Coolify garde sa configuration (projets, réglages,
historique), pas les données de tes applications ni de tes bases. Celles-là se sauvegardent à
part : c'est l'étape 6.

### B5. n8n

```text
Déploie n8n depuis les services prêts à l'emploi de Coolify, sur n8n.mondomaine.fr, avec des données persistantes. Explique-moi où elles sont stockées et comment les sauvegarder.
```

### B6. code-server avec Coolify

Coolify propose code-server en un clic, mais il tourne alors dans un conteneur : son terminal
voit le conteneur, pas ton serveur. Pour parler à Claude Code sur le serveur entier, comme dans
le chemin A, installe code-server directement sur le serveur :

```text
Installe code-server directement sur le serveur, pas dans un conteneur, en service pour mon utilisateur, avec un mot de passe long et unique, sans qu'il soit joignable directement depuis internet. Publie-le sur code.mondomaine.fr à travers le proxy de Coolify. Explique-moi la solution retenue.
```

## 6. Les sauvegardes, et le test qui prouve qu'elles marchent

```text
Mets en place une sauvegarde chiffrée et quotidienne de ce qui compte sur ce serveur (données de n8n, fichiers de configuration, REGISTRE.md). Pour commencer, garde-la dans un dossier du serveur, et dis-moi quel stockage hors du serveur tu recommandes et ce qu'il faudrait pour l'y envoyer. Ne m'affiche jamais la clé de chiffrement : dis-moi où elle est. Puis fais un vrai test : restaure la dernière sauvegarde dans un dossier temporaire, et montre-moi que les fichiers sont bien là. Note tout dans REGISTRE.md.
```

Une sauvegarde qui reste sur le serveur ne protège pas d'un serveur perdu : demande ensuite à
Claude de l'envoyer vers un stockage externe (lors de notre test, il a recommandé Backblaze B2,
région Europe, gratuit jusqu'à 10 Go), et d'ajouter une alerte en cas d'échec. Range la clé de
chiffrement dans ton gestionnaire de mots de passe : sans elle, aucune sauvegarde ne se relit.

Une sauvegarde qu'on n'a jamais restaurée n'est pas une sauvegarde. Sur mon serveur, le test de
restauration complet prend moins de deux minutes.

## 7. L'entretien du mois

```text
Fais le point d'entretien du mois : mises à jour en attente (système, Docker, code-server, image de n8n), espace disque, services en échec, ports ouverts, certificats qui expirent bientôt, date de la dernière sauvegarde. Corrige ce qui est sans risque, liste-moi le reste avec ta recommandation, et mets REGISTRE.md à jour.
```

Tu peux même le programmer pour qu'il tourne tout seul le premier de chaque mois : demande à
Claude d'en faire une tâche planifiée (un cron) sur le serveur.

## Le passage à l'action (pour ceux qui veulent se lancer)

Si tu veux te lancer, loue ton serveur et suis les étapes 0 à 3. Apporte trois preuves à la
Permanence Technique du vendredi 13 novembre, de 12h30 à 13h30 :

1. une capture de Claude Code lancé sur ton serveur ;
2. ton REGISTRE.md avec au moins trois lignes ;
3. la liste des ports ouverts, avec seulement ceux dont tu as besoin.

En bonus, n8n ou code-server ouvert en HTTPS sur ton sous-domaine. Masque l'adresse de ton serveur
sur tes captures.

## Les sources

- Claude Code, installation et configuration requise : https://code.claude.com/docs/en/setup
- Claude Code, connexion depuis un serveur sans navigateur :
  https://code.claude.com/docs/en/authentication
- Docker sur Ubuntu : https://docs.docker.com/engine/install/ubuntu/
- Docker et le pare-feu : https://docs.docker.com/engine/network/packet-filtering-firewalls/
- Caddy et le HTTPS automatique : https://caddyserver.com/docs/automatic-https
- code-server, installation : https://coder.com/docs/code-server/install
- code-server, l'exposer sans danger : https://coder.com/docs/code-server/guide
- n8n avec Docker Compose : https://docs.n8n.io/hosting/installation/server-setups/docker-compose/
- Coolify, installation : https://coolify.io/docs/get-started/installation
- Coolify, pare-feu : https://coolify.io/docs/knowledge-base/server/firewall
- Coolify, sauvegarde : https://coolify.io/docs/knowledge-base/how-to/backup-restore-coolify
