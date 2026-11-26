# Claude Design : les phrases du live

**École Noésia · live du jeudi 26 novembre 2026 · Brice Gachadoat**

Depuis le 16 septembre, Claude Design n'est plus un site à part : il vit dans
Claude, sur le web, dans Claude Desktop et dans Claude Code. Voici les phrases
du live, dans l'ordre, testées le jour même sur une marque fictive partie de
zéro : Bonne Mie, une sandwicherie à Rouen, et sa mascotte Bomi. Copie-les,
puis remplace Bonne Mie par ton activité.

> Testé le 26 novembre 2026 sur claude.ai. Les durées varient selon la charge :
> lance une génération, et pendant qu'elle tourne, lance la suivante dans une
> autre conversation.

## Avant de commencer

- Un compte Claude. Claude Design marche sur tous les plans, mais les design
  systems demandent Pro, Max ou au-dessus.
- Une conversation par étape : le design system, le wireframe et la
  maquette, la mascotte, puis chaque support. Plusieurs peuvent tourner en
  même temps.
- Si tu as déjà un logo ou une charte : **Design** › **Système de design** ›
  **Importer des fichiers de marque**, et dépose-les avant le premier prompt.
- Claude Design ne crée pas de photos. Pour une photo, passe par un générateur
  d'images (Gemini, par exemple), puis glisse le résultat dans Claude.

## La liste des fichiers à réunir pour un bon design system

- Le logo, en SVG ou en PNG à fond transparent.
- Deux ou trois photos : ta boutique, ton produit, ton équipe.
- Un vrai exemple : une page de ton site, une plaquette, un ancien deck.
  Un exemple fini lui en apprend plus qu'une palette.
- Six lignes sur ton ton : à qui tu parles, comment, les mots que tu bannis.
- Ta charte graphique en PDF, si elle existe.

## Étape 1. Regarder les meilleurs, puis quatre directions (environ 4 min 30)

Lance-la depuis **Design** › **Design** (le canevas). Depuis « Système de
design », Claude te demandera où poser les directions : réponds « un canevas
à part ».

```text
Je crée la marque d'une sandwicherie, Bonne Mie, à Rouen : des sandwichs faits
minute, à emporter le midi ou livrés aux bureaux du quartier.

Avant de dessiner, regarde comment font les plus grandes sandwicheries : Pret
A Manger, Subway, Cojean, Jimmy John's et Jersey Mike's. Leurs couleurs, leurs
polices, leurs menus, et surtout leurs mots : slogans, noms de sandwichs,
textes des boutons. Résume en cinq lignes ce qu'elles font toutes, puis ce que
Bonne Mie peut faire autrement.

Ne construis pas encore le design system. Montre-moi quatre directions
simples, côte à côte sur le canevas, vraiment différentes les unes des autres.
Pour chacune : un nom, un logo en texte, deux polices Google Fonts (pas
Fraunces), quatre couleurs au plus, et le haut de la page d'accueil du site.

Trois mots pour la marque : généreuse, rapide, franche.

Puis arrête-toi : je choisirai moi-même la direction. Réponds en français.
```

Claude cherche sur le web et cite ses sources. Chez nous, il a trouvé que
toutes les enseignes promettent « frais » : il a proposé de laisser tomber
ce mot.

## Étape 2. Choisir avec tes mots, pas avec un numéro (environ 1 minute)

Dis ce que tu aimes et ce que tu n'aimes pas dans chaque direction. Claude
en fait une nouvelle.

```text
La 1 a un rouge trop criard, la 2 fait générée par IA. La 3 est pas mal, mais
le jaune attaque trop fort ; j'aime l'idée du ticket. La 4, c'est la police
qui me plaît, mais les boutons sont trop droits. Trouve un mix entre la 3 et
la 4, sans couleur criarde, avec un style plus populaire. Réponds en français.
```

## Étape 3. Le design system complet (environ 4 min 30)

```text
Je valide Kraft (5). Construis maintenant le design system complet de Bonne
Mie à partir de cette direction : le ton (tutoiement, généreux, rapide et
franc, avec les mots à employer et à éviter, tirés de ton étude des
concurrents), les couleurs, les polices, les espacements, les angles, les
ombres, et les composants de base (bouton, carte sandwich, menu du jour,
ticket de commande, formulaire de plateaux pour les bureaux). Prévois une
place pour la mascotte, Bomi, que je créerai juste après. Écris et réponds
tout en français.
```

Le ton tiré des concurrents (les mots à employer et à éviter) atterrit dans
le design system : toutes tes créations suivantes le respecteront.

## Étape 4. La mascotte, dans sa propre conversation (environ 9 minutes)

Nouvelle conversation, bouton **+** › **Système de design** › coche le tien.

```text
Crée la mascotte de Bonne Mie avec le design system Bonne Mie joint : Bomi, un
petit pain rond et doré, avec des yeux, des bras et des jambes, dessiné dans
le style Kraft (trait feutre, couleurs de la palette). Fais-le en SVG.

Anime-le de six façons que je pourrai réutiliser sur le site, dans les
présentations et dans les vidéos : un coucou de la main, un saut de joie, un
clin d'œil, une course pressée (la livraison au bureau), un pouce levé, et un
« merci, bon appétit ». Montre les six dans un artefact que je peux ouvrir.

Ajoute ensuite Bomi au design system Bonne Mie, avec une règle simple sur
quand l'utiliser et quand s'en passer, et écris en tête de la présentation du
design system le chemin exact du logo et des fichiers de Bomi. Si tu ne peux
pas modifier le design system depuis cette conversation, dis-le-moi. Réponds
en français.
```

Une autre conversation peut enrichir le design system : Claude l'a fait
lui-même. Si ton design system n'a **pas de fichier logo** (c'est le cas
quand tu pars de zéro), demande-le dans la foulée (environ 1 minute) :

```text
Crée maintenant le logo de Bonne Mie en fichier SVG, dans le style du design
system, en version couleur et en version une encre. Range-les dans les
fichiers du design system et écris leur chemin exact en tête de sa
présentation. Réponds en français.
```

Les SVG animés ne bougent pas dans PowerPoint : pour un deck exporté,
demande la version vidéo.

## Étape 5. Le wireframe, puis la maquette (5 minutes, puis 9 minutes)

Une conversation ordinaire suffit, sans menu à chercher :

```text
Fais-moi un wireframe (maquette fil de fer, en noir et blanc, sans couleurs ni
images) de la page d'accueil du site de Bonne Mie, une sandwicherie à Rouen :
des sandwichs faits minute, à emporter le midi ou livrés aux bureaux du
quartier. La page doit servir deux publics : les passants qui veulent
commander vite pour midi, et les entreprises qui veulent des plateaux livrés
pour leurs réunions. Une version ordinateur et une version téléphone, côte à
côte.
```

Puis, **dans la même conversation** (une autre conversation ne voit pas ton
wireframe) : bouton **+** › **Système de design** › coche le tien.

```text
Transforme ce wireframe en maquette finale de la page d'accueil, avec le
design system Bonne Mie joint et sa mascotte Bomi (utilise les vrais fichiers
indiqués en tête de sa présentation, en respectant sa règle). Garde la même
structure. Version ordinateur et version téléphone, côte à côte. Réponds en
français.
```

Tu veux cliquer dedans avant de coder ? Toujours dans la même conversation :

```text
Fais de cette maquette une page web complète et cliquable, dans un artefact
que je peux ouvrir.
```

## Étape 6. Les supports (environ 8 minutes chacun, en parallèle)

Une nouvelle conversation par support, avec ton design system joint
(**+** › **Système de design**).

Le deck pour tes clients :

```text
Crée la présentation que Bonne Mie montre aux entreprises du quartier :
l'offre « Plateaux pour vos réunions » (commande la veille avant 16h,
livraison à l'heure dite, trois formules selon le nombre de personnes, des
options végétariennes). Huit diapositives aux mises en page différentes :
couverture, le problème, notre solution, comment ça marche en trois étapes,
les trois formules et leurs prix, un témoignage client, les chiffres clés,
contact. Utilise le vrai logo et les vrais fichiers de Bomi indiqués dans le
design system, en respectant sa règle. Réponds en français.
```

Claude laisse les prix et le témoignage vides ou entre crochets : il
n'invente pas tes chiffres ni tes clients.

Le compte rendu de tes chiffres du mois :

```text
Crée le compte rendu mensuel de Bonne Mie pour novembre 2026, en six
diapositives : le chiffre d'affaires du mois comparé à octobre, le nombre de
transactions et le panier moyen, les ventes du midi comparées aux livraisons
aux bureaux, les cinq sandwichs les plus vendus, le chiffre d'affaires jour
par jour en graphique, et trois points à retenir pour décembre. Invente des
chiffres réalistes pour une petite sandwicherie de quartier, et écris
clairement sur la couverture qu'ils sont fictifs. Utilise le vrai logo du
design system. Réponds en français.
```

Avec tes vrais chiffres : joins l'export de ta caisse ou de ton logiciel de
facturation, et retire la phrase « invente des chiffres ».

Pour un deck : **Télécharger** › PowerPoint ou PDF. Choisis « polices
standard » si la personne qui l'ouvre n'a pas tes polices.

## Étape 7. Passer à Claude Code pour développer

- Depuis Claude : **Design** › **Concevoir dans la base de code**. Claude
  Code s'ouvre sur le web : choisis l'environnement, c'est-à-dire le dépôt de
  ton projet.
- Depuis le terminal : colle l'adresse de ta maquette dans Claude Code, ou
  attache-la avec `/artifacts`. Ta session doit être connectée avec `/login`.
- Tout dans Claude Code : `/design` ouvre le même canevas, et Claude
  connaît déjà tout ton projet. `/slides` fait la même chose pour un deck.

```text
Développe le site de Bonne Mie à partir de cette maquette : [colle ici
l'adresse de l'artefact]. Utilise le design system Bonne Mie et les vrais
fichiers de Bomi.
```

## Les trois astuces qui font la différence

- Étudie les meilleurs de ton secteur, surtout leurs mots, avant de
  dessiner. Range ce que tu apprends dans le design system.
- Choisis tes polices. La police par défaut se repère tout de suite :
  nomme celle que tu veux, ou interdis celle qui ne te plaît pas. Pour
  trouver une paire : https://www.fontshare.com et https://fontjoy.com
- Donne l'adresse de tes fichiers. Une autre conversation ne devine pas
  ton logo ni ta mascotte : leur chemin doit être écrit en tête de la
  présentation du design system.

## Modifier sans tout refaire

- La conversation pour les grands changements.
- Le commentaire : clique sur une zone du canevas, demande un changement
  précis.
- L'édition directe : déplacer, redimensionner, retaper un mot. Elle ne
  consomme pas de crédit.
- Changer une police dans le design system ne met pas à jour ce qui existe
  déjà : demande à chaque création « applique la nouvelle police du design
  system ».
- Il n'y a pas d'historique des versions : demande une copie avant un gros
  changement.

## Avant le 14 décembre : récupère tes projets de l'ancien site

Le site claude.ai/design ferme le 14 décembre 2026.

1. Dans Claude, ouvre **Design** (barre de gauche).
2. Dans le bandeau « Claude Design se trouve maintenant ici », clique sur
   **Déplacer** : tes projets passent dans Claude.
3. Tes conversations et tes commentaires de l'ancien site ne suivent pas :
   copie ce que tu veux garder.
4. Les liens publics de l'ancien site cessent de fonctionner : remplace ceux
   que tu as envoyés à des clients.

L'aide d'Anthropic, pas à pas :
https://support.claude.com/en/articles/17440474
