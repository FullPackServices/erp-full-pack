# SaaS Full Pack Services

PME de coffrets et caisses bois sur mesure à Épernay, 5 opérateurs en atelier
(GREGORY, JORDAN, MAUD, PHILIPPE, THIERRY).
Fabrication à la commande : chaque commande a sa propre nomenclature.
Volume : 20 à 30 commandes par mois.

Objectif : réunir dans un seul outil le classeur Excel (nomenclature, débit,
temps, coût matière) et la partie production que l'ERP EBP ne couvre pas.

Contexte métier complet : @docs/cadrage-erp.md
Référence de calcul : docs/classeur-reference.xlsm
(feuilles Prototype, CALCUL BOIS, Composant, Type de Coupe, Mat Premiere)

## Stack

Next.js (App Router) + TypeScript, PostgreSQL, Prisma ORM 8.
Une seule application web : bureau, TV d'atelier et tablette.
Connexion atelier fiable, donc pas de mode hors ligne.

### Prisma 8, et non 7

Prisma ORM 8 a changé en profondeur. Ne pas écrire du Prisma 7 de mémoire :

- Le fichier s'appelle `contract.prisma`, pas `schema.prisma`, et sa premiere
  ligne doit etre `// use prisma-8`.
- Il ne contient plus de bloc `generator` ni `datasource` : la connexion et
  les chemins vivent dans `prisma.config.ts`.
- `@default(cuid())` est refuse, ecrire `@onCreate(cuid(2))`.
- `@updatedAt` devient `temporal.UpdatedAt`, et la date de creation
  `temporal.CreatedAt`, tous deux sans parenthèses.
- `Decimal @db.Decimal(10, 2)` devient `Decimal(precision: 10, scale: 2)`.
- Apres modification du contrat : `npx prisma contract emit`.
- L'application importe `@prisma/orm-postgres`.

Prisma 8 installe ses propres agent skills. En cas de doute sur la syntaxe,
les consulter plutôt que se fier à la mémoire : `npx prisma skills sync`.

## Architecture cible

Interface web unique, trois publics : direction, administration, atelier.

Six modules sur une base de données centralisée :

| Module          | Contenu                                                        |
| --------------- | -------------------------------------------------------------- |
| CRM & Clients   | clients, contacts, historique des affaires, devis, relances      |
| Commandes       | affaires, dimensions saisies, nomenclature calculée, BAT         |
| Production      | ordres de fabrication, gamme, pointage, vue TV atelier           |
| Planning        | charge par centre de travail, ordonnancement, dates de livraison |
| Stocks & Achats | matières, seuils, commandes fournisseurs, refendage sous-traité  |
| Coûts & KPI     | coût matière, coût main-d'œuvre, marge par commande, rebut       |

## Règles métier

- Jamais de catalogue de produits finis figé : la nomenclature se calcule
  à partir des dimensions saisies et du modèle produit.
- Les formules viennent du classeur. Toute règle de débit, de temps ou de
  coût cite en commentaire la feuille et la cellule d'origine.
- Le coût matière se calcule sur les panneaux achetés, nombre entier et
  gâche incluse, jamais sur la consommation théorique.
- Les quantités lancées valent la quantité commandée majorée de 5 %.
- Temps prévu d'une opération = temps de réglage (5 min par défaut, compté
  une seule fois par opération et par commande) + temps unitaire × quantité lancée
  (par coffret ou par pièce selon la portée de l'opération).
  Une personne par poste. Référentiel : les 36 opérations de data/operations.csv.
- La gamme est saisie, jamais déduite : l'enchaînement des opérations et le
  centre de travail sont renseignés à la main sur le modèle produit, puis
  corrigeables affaire par affaire.
- Décision du gérant (déc. 2026) : l'ERP sert d'abord à l'atelier ; EBP garde
  les devis (bureau), les factures (comptable) et la comptabilité. Les prix d'achat
  se saisissent dans l'ERP (Stocks, colonne réservée au bureau) ; le prix de vente
  est facultatif, repris du devis EBP (`numeroEbp` fait le lien). L'ERP ne génère ni
  facture ni bon de livraison. Les articles gardent leur code EBP.
- Le pont EBP tient dans un seul module isolé. Aucun identifiant EBP ne sert
  de clé primaire : EBP doit pouvoir partir plus tard sans réécrire le reste.
- Toute table touchant les prix est inaccessible au rôle opérateur.

## Conventions

- Français pour les noms de modèles, de champs et d'interface. Le métier est
  en français, le code le reste aussi.
- Montants et dimensions en Decimal, jamais en Float.
- Dimensions en millimètres, temps en minutes, montants en euros HT.
- Un test par règle de calcul (matière, temps, marge) avant de passer au
  lot suivant. Une erreur de calcul se voit à la facture.

## Lots

1. Référentiels : pièces, 36 opérations, centres de travail, types de coupe,
   matières avec leur code EBP, clients.
2. Modèle produit : modèles par typologie, formules de dimensions, gamme.
3. Débit et coût matière : portage des formules de CALCUL BOIS.
4. Atelier : ordres de fabrication, vue TV, pointage tablette.
5. Pont EBP : articles et prix descendent, le chiffrage remonte.
6. Pilotage : marge par commande, temps réels contre prévus, rebut.

## Lot en cours

Lot 1 : référentiels. Contrat dans `prisma/contract.prisma`, seed dans
`prisma/seed.ts` depuis `data/operations.csv`.

Fait : contrat appliqué par migration, seed relançable des 36 opérations et
des paramètres, règle de temps portée et testée, écrans de consultation et de
saisie des référentiels (Next.js App Router, `src/app`).

Prochaine étape : charger les types de coupe et les matières, puis le modèle
produit du lot 2.

Ergonomie : le gérant raisonne commande par commande, à travers les 10 étapes
de son document de processus, pas par référentiel. La maquette de
`prototype/` (en cours de validation) fixe ce parcours ; les écrans des lots
2, 4 et 6 doivent le reprendre.

Planning : chronologie façon Notion (une barre par commande, couleur par
étape, glisser pour fixer une date de début). Capacité : 5 opérateurs ×
35 h par semaine (le paramètre `nb_operateurs_atelier` l'emporte, sinon le nombre de
personnes listées), paramètres `nb_operateurs_atelier` et
`heures_semaine_operateur`.

Planning : une ligne par commande, nom à gauche (client, référence, produit),
période en couleur d'essence, charge de l'atelier en bas. Pas de symbole.
Chaque commande a une référence interne (`numero`, saisie ou proposée, unique)
et un code client (`codeClient`, facultatif).

Pièces d'une commande : à la création, GCG, GCD, Dessus, Dessous, Fond,
Tirette, dans cet ordre. Au lancement, cet ordre est figé (`ordonnerPieces`) ;
le coffret monté vient en dernier. Pièces optionnelles de la palette : guillotine
haute et basse, berceau haut et bas, cale amovible, tasseaux, charnière, fermoir.
Chaque pièce porte une essence de bois, des dimensions, un commentaire et une
photo (`imageUrl`, via la capacité `assets`). Le BAT est joint à la commande
(`batImageUrl`). Photo, BAT et références du sur mesure acceptent une image (JPEG, PNG, WebP) ou un PDF : l'adresse d'un PDF se termine par `#pdf` (`estPdf`), il s'affiche en lien « Ouvrir le PDF » et, sur les feuilles A4, en mention « PDF joint » (pas d'aperçu imprimé).

Feuilles de production : une par ordre de fabrication, au format A4 recto. La
maquette les télécharge en HTML (capacité `downloads`) ; l'impression se fait
depuis le fichier, car la page de l'artefact ne peut pas ouvrir la boîte
d'impression. Dans l'application Next.js, l'impression sera directe.

Atelier : bandeau d'indicateurs pour le responsable (opérations en cours, pièces
faites du jour, productivité, occupation, machines, retards, pointages ouverts
depuis plus de 8 h, rebut).

Indicateurs : volet dédié (commercial, délais, production, qualité,
rentabilité), chaque carte dit son calcul et son objectif.

Logo : `prototype/logo-full-pack.png`, à utiliser partout (volet, accès,
documents). Couleurs du planning : par essence de bois, définies dans
`COULEURS_ESSENCE` (prototype/apercu-processus.html). Familles de coffrets :
13 références, dans `FAMILLES`.

Tableau de bord : maquette validée à relire avant intégration, dans
`prototype/maquette-tableau-de-bord.html`. Ses chiffres sont des exemples ;
l'intégration doit les calculer depuis les commandes, les pointages et le
planning. Les alertes « stocks insuffisants » viennent du volet Stocks.

Demandes d'évolution : l'Assistant de la maquette range les idées du gérant
dans la collection `demandes` de l'artefact
(https://claude.ai/artifact/EiMprqCxV6v7acasA7AvHt). Pour « traiter les
demandes » : les lire avec ArtifactData, les réaliser, passer leur `statut`
à `encours` puis `livree` et écrire un mot dans `reponse`.

La 3D des pièces a été retirée à la demande du gérant : l'étape 2 garde la
nomenclature, les opérations par pièce et le croquis coté des OF.

Temps réels : Indicateurs → « Temps réels et objectifs ». Par opération, réel
moyen = (temps pointé − réglage) ÷ (pièces faites × passages), sur toutes les
commandes ; comparé à l'objectif (`objectifMin` sur l'opération, facultatif)
ou, à défaut, au temps prévu. Au-delà de 125 % : « trop long », listé dans
« Prestations à revoir » avec le surcoût de main-d'œuvre. Par famille : temps
pointé ÷ coffrets lancés des commandes fabriquées (étape 7+). Le chiffrage
d'une commande propose le temps recalculé avec ces moyennes, et la moyenne de
sa famille. « Utiliser » remplace le temps prévu du catalogue par le réel :
c'est le gérant qui décide, rien ne change seul.

Tableau de bord : mise en page de `prototype/maquette-tableau-de-bord.html`
(4 indicateurs, évolution CA / commandes / heures prévues et réalisées par
semaine, mois, année ou période libre, suivi de production, machines, alertes),
tous les chiffres calculés. Les graphiques d'activité de l'ancien tableau sont
sous Indicateurs. Le planning affiche les numéros de semaine ISO (S48…) et s'ouvre en « Tout voir » :
la frise entière tient dans la largeur de la page, sans défilement horizontal.

Stocks : volet « Stocks » de la maquette (collections `stocks` et
`mouvementsStock`). Quantités entières, seuils et prix d'achat (bureau seulement,
valeur du stock) : entrées, sorties rattachées à une commande, inventaires,
liste « À commander » par fournisseur, alerte au tableau de bord. À reprendre
dans le lot 5 : rapprochement avec les articles EBP.

Atelier d'abord : sans prix de vente saisi, le tableau de bord montre les heures
réalisées et le temps tenu au lieu du CA et de la marge ; le prix de vente n'est plus
requis pour avancer à l'étape 3.

Orientation tranchée avec le gérant : ERP industriel sur mesure, construit
ensemble ; EBP garde la comptabilité (prix, factures, articles de vente) ; une
licence Odoo unique pourra être ajoutée plus tard. Le SaaS couvre donc la
production, le planning, les stocks, les achats (quantités) et la qualité.

Achats : bons de commande fournisseurs (collection `achats`) créés depuis
« À commander », statuts à envoyer / envoyé / reçu, réception partielle ou
totale qui crée les entrées de stock, bon A4 sans prix. Maintenance : journal
d'interventions par machine (collection `interventions`, panne ou entretien),
machine « en maintenance » pendant une intervention ouverte, entretien préventif
tous les N jours, alertes au tableau de bord. Documents A4 (capacité
`downloads`) : devis client à l'étape 2, bon de commande fournisseur, étiquettes
de palette A5 à l'étape 8 (le bon de livraison reste dans EBP). Qualité : cause principale de chaque rebut, graphique « Rebut par
cause » dans Indicateurs. Pas encore faits : absences et capacité variable,
sous-traitance dans le planning, notifications.

Feuille de prise de commande : A4 recto, 2 pages, vierge (Commandes, Nouvelle
commande) ou pré-remplie (étape 1). Elle reprend toute la grille tarifaire 2027
(`GRILLE` dans le prototype : gammes, formats, essences, calage, ouverture,
finitions, marquages, frais techniques) sans aucun prix, la grille n'étant pas
officielle. Les listes du prototype suivent la grille : typologies « caisse
clouée » et « coffret à charnières », marquage « découpe laser » ajouté.

Tableau de bord : un seul volet (les anciens « Indicateurs » en sont des onglets :
vue d'ensemble, indicateurs détaillés, temps réels ; `#indicateurs` y mène encore),
une seule période (semaine, mois, 3 mois, année, libre) pour tout. Objectifs : volet
de réussites, jamais de reproches : opérations terminées dans le temps prévu (ou
l'objectif de temps, `objectifMin`), commandes fabriquées dans le temps, livraisons à
l'heure, réussites par personne, cinq objectifs d'équipe (`dansTemps` 80 % par
défaut, livraisons à l'heure, productivité, rebut, marge). À la fin d'un pointage
dans le temps, la tablette affiche « ★ Bravo ». Lisibilité : chaque volet doit se lire
avec le moins de défilement possible (grilles à 2 colonnes, listes courtes).

Portée des opérations : chaque opération porte `portee` = `piece` (le temps se
compte pour chaque pièce faite : quantité lancée × pièces par coffret) ou `coffret`
(une fois par coffret assemblé : collages, poses, conditionnement). Elle se règle
dans Réglages → Opérations (proposée d'après la liste des opérations de coffret
tant qu'elle n'est pas confirmée) ; la nomenclature n'offre sur une pièce que les
opérations par pièce, et sur « Coffret assemblé » que celles du coffret. Le temps
de réglage est compté UNE SEULE FOIS par opération et par commande (sur sa première
ligne), même si elle se fait sur plusieurs pièces. Prototype : `prototypeRequis`
(vrai par défaut) et `prototypeQte` (1 par défaut) ; sa gamme complète (réglages
compris) s'ajoute au coût de main-d'œuvre du chiffrage et à la charge du planning
tant qu'il n'est pas validé ; temps réel saisi à l'étape 3 (`prototypeMinReel`).

Bois : les articles de bois vivent dans Stocks (`bois: true`, essence, épaisseur,
largeur, longueur, famille de débit panneau ou planche, code article EBP), sans
prix (EBP, lot 5). Une quantité vide = « à compter » : ni rupture ni alerte. Types
de coupe : surcotes de débit et retrait de plaque (40 mm en longueur et en largeur
pour les 14 types fournis). Besoin en bois d'une commande (chiffrage) : pièces
finies + surcotes, rangées en grille dans la plaque diminuée de son retrait, fil
dans le sens de la longueur, prototype compris : nombre entier de plaques ou
planches, comparé au stock. Estimation, pas un calepinage.

Débit et chutes : le besoin en bois range les pièces par rangées (largeur
décroissante) dans la plaque diminuée de son retrait ; une pièce plus étroite se loge
d'abord dans la place libre en bout de rangée ou à côté des grandes pièces (une chute)
avant d'ouvrir une nouvelle plaque. Le chiffrage liste les chutes réutilisées et le
taux d'utilisation ; la feuille de production de chaque pièce dit où elle est coupée,
« dans les chutes des DES », et « Garder les chutes » pour la pièce qui les donne.

Expédition (étape 8) : `adresseLivraison` (saisie dès l'étape 1), `contactLivraison`,
`nbPalettes` ou `coffretsParPalette` (la dernière palette prend le reste),
`mentionLivraison`. Une étiquette A5 par palette : destinataire, adresse, commande,
produit, coffrets sur la palette. Sans prix.

Deux types de commande, choisis dès la première étape (`mode` sur la commande :
`classique` ou `surmesure`, absent = classique). Même parcours en 10 étapes, même
nomenclature, même planning ; seule la saisie de la demande change. Classique :
formulaire guidé sur nos modèles (typologie, famille, dimensions, essence, finition,
marquage) et options de la grille cochables (`options`). Sur mesure : cahier des
charges libre (`cahier` : projet, dimensions, matériaux, assemblage, accessoires,
finitions, personnalisation, contraintes, lignes libres, images), pièces à construire
une à une à l'étape 2, exclu des moyennes par famille. Le type se change sans perte de
données. Il est visible dans la liste (filtre), l'en-tête, la fiche de prise de
commande (deux versions A4), le devis et les feuilles de production.

Commande standard depuis la bouteille : à la création d'une commande classique (et sur
la fiche, « Cotes depuis la bouteille »), on choisit le format (champenoise, magnum… `BOUTEILLES`)
et le nombre ; les cotes extérieures et les pièces à débiter (`tableDebit`) se calculent.
Hypothèse : bouteilles couchées côte à côte, une couche. Longueur = hauteur de bouteille + jeu
en longueur + 2 parois ; largeur = n × diamètre + (n + 1) jeux + 2 parois ; hauteur = diamètre +
jeu en hauteur + 2 parois. Jeux, épaisseur et cotes des bouteilles sont des valeurs PROPOSÉES
(non mesurées), réglables dans Réglages → Standards de coffret (paramètres `std_*`) ; choisir
une famille de `FAMILLE_DEF` préremplit format et nombre ; modifier les cotes à la main
reste possible (sur mesure, hors standard). Commande : champ `bouteille`. À valider avec le
gérant, puis à remplacer par les formules du classeur (lot 2).

Accès et accueil : le mot de passe est redemandé à chaque ouverture de l'ERP (la session
vit en mémoire, rien n'est retenu par l'appareil), puis une page « Bienvenue sur Full Pack
Services » (`vueAccueil`, aussi sur `#accueil`) montre l'état du jour (commandes en cours, en
fabrication, à livrer cette semaine, en retard, alertes) et des raccourcis. Tableau de bord
allégé : 4 indicateurs, un seul graphique d'évolution au choix (CA, commandes, heures), machines
repliées ; les 5 familles d'indicateurs détaillés sont repliées avec leurs 3 chiffres clés
visibles, les graphiques d'activité repliés ; « Temps réels » ne liste que les opérations
mesurées (bouton pour voir les autres).

Archives et réassort : volet « Archives » (`vueArchives`) = commandes réalisées (livrées,
facturées ou clôturées, hors devis refusés), avec recherche (client, produit, numéro, cote)
et filtre par famille. « Refaire en réassort » (`creerReassort`) recopie le produit tel que
fabriqué (cotes, pièces, gamme, essence, finition, BAT, adresse) dans une nouvelle commande
qui démarre à l'étape 2 : pas de nouvelle demande, prototype non requis, prix vide (EBP reste
la source), quantité et date saisies. Champs `reassortDe` / `reassortNumero` ; l'original
n'est jamais modifié. Pointages, contrôles et dates d'avancement ne sont pas copiés.

Rôles bureau / atelier : une seule porte de connexion, un seul champ : le mot de passe reconnu
donne le rôle (pas de choix d'espace). Deux mots de passe (Réglages → Accès ; le bureau définit celui de
l'atelier, différent du sien). Bureau : tout, prix compris. Atelier : atelier, planning et stocks
seulement (`VUES_ATELIER`), jamais un prix : pas de fiche commande, de tableau de bord, d'archives,
d'assistant ni de réglages ; les routes interdites renvoient à l'atelier, le planning ne se
déplace pas. `roleAcces()` / `estAtelier()`. Dans la maquette c'est un filtre d'affichage : dans
l'application Next.js, le rôle atelier doit être refusé par le serveur sur toute table de prix.

Famille de produit : liste déroulante des 13 `FAMILLES` (création et étape 1),
sans saisie libre ; une valeur ancienne reste visible « hors liste ». Facultative.

Assistant : connaît commandes (avec semaines), planning, machines occupées,
stocks, prestations trop longues et alertes. Briefing de la semaine en un clic.
Il propose des actions (mouvement de stock, nouvel article, seuil, début au
planning, objectif de temps) sous forme de lignes `ACTION: {json}` que la page
transforme en cartes : rien ne s'applique sans le clic « Appliquer » du gérant,
jamais sur les prix. Les numéros de commande des réponses sont des liens.

Plan d'atelier : la maquette porte une vue de dessus interactive des 16
machines, en SVG, à l'échelle, dans un seul rectangle « Atelier » (les zones
ont été retirées à la demande du gérant). En mode « Administration », glisser
une machine la déplace, sa poignée carrée (coin bas-droit) change sa taille, par
pas de 5 cm, enregistrées sur le centre. Le fond de carte ne bouge jamais : la
vue se règle par + / − et « Tout voir ». Une machine est un centre de travail, jamais
un second référentiel ; son statut « en production » se déduit des pointages
ouverts et ne se saisit pas. Architecture et modifications de contrat à
appliquer : `docs/plan-atelier.md`.

### Commandes

```
npm run dev                 # application sur http://localhost:3000
npm run seed                # recharge data/operations.csv, sans doublon
npm test                    # tests des règles de calcul
npm run typecheck
npx prisma contract emit    # après toute modification du contrat
npx prisma db update        # aligne la base de dev sur le contrat
```

### Qui possède quelle donnée

Ce partage est ce qui permet de relancer le seed sans rien perdre :

- Les temps, le réglage, le nombre d'opérateurs, le nom, la catégorie et la
  machine d'une opération se modifient directement dans l'écran Opérations
  (maquette : Réglages → Opérations). Le gérant en est le propriétaire : le
  CSV ne sert plus qu'à l'amorce. À faire dans l'application Next.js : le seed
  ne doit plus réécrire un temps déjà saisi (aujourd'hui il le réécrit).
- Le centre de travail et la catégorie se saisissent dans l'application. Une
  cellule vide du CSV vaut « non renseigné », jamais « à effacer » : le seed
  ne les écrase pas.
- Les valeurs de paramètres appartiennent au gérant. Le seed crée les clés
  manquantes, remplit celles restées vides depuis la définition, et ne
  réécrit jamais une valeur saisie.
- Taux horaire atelier tranché : 32,50 € HT de l'heure et par salarié. Il
  multiplie les heures de main-d'œuvre, c'est-à-dire le temps prévu fois le
  nombre d'opérateurs du poste, et non le seul temps au poste.
- Les prix d'achat des articles appartiennent au gérant et au bureau : saisis dans
  Stocks (`prixAchat`, € HT par unité), jamais visibles du rôle atelier. Le coût du bois
  d'une commande se calcule (plaques entières du besoin en bois × prix d'achat) ; un
  coût matière saisi à la main le remplace. Le pont EBP (lot 5) devient facultatif.

## À trancher (bloquant selon le lot)

- Centre de travail de chaque opération : 34 des 36 sont proposées par
  déduction dans la maquette et attendent confirmation. Une proposition n'est
  pas exportée vers data/operations.csv. Restent sans réponse : le marquage
  laser (aucun laser à l'atelier) et la dégauchisseuse, qui ne reçoit aucune
  opération. La « Cale carton » a été supprimée à la demande du gérant : elle
  reste dans data/operations.csv tant que la ligne n'y est pas retirée.
- Hébergement du serveur et base de données : pas encore choisi. Les données
  sont aujourd'hui dans le magasin de l'artefact (privé, sans comptes par
  personne). Bloquant pour une mise en service.
- Cotes réelles de l'atelier et implantation des machines : les positions de
  la maquette sont une proposition.
- Formules de dimensions du coffret à charnière (lot 2).
- Contrôle d'accès par rôle : la maquette n'a qu'un mot de passe partagé
  (empreinte SHA-256 salée, vérifiée dans le navigateur : un verrou d'usage,
  pas une sécurité). Les tables de prix doivent être fermées au rôle
  opérateur. Bloquant pour une mise en service en atelier.
