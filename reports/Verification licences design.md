# Vérification des licences design — 30/11/2026

Passe de vérification du rapport « Ressources design et skills IA » (même date). Objectif : remplacer les affirmations tirées d'extraits de recherche par la lecture des pages officielles de licence, et en tirer les règles d'usage pour AFG Bank Gabon et Cloud Communication.

Détail clause par clause, avec citations datées : `research_notes/Verification licences/` (banques_images.md, musique_templates_motion.md, elements_gratuits.md).

---

## 1. Synthèse

**Couverture.** 35 ressources contrôlées, environ 130 pages officielles ouvertes le 30/11/2026 (navigateur sans interface, horodatage conservé). Cinq citations décisives ont été recontrôlées dans les pages téléchargées : seuil de 50 salariés d'Envato, seuils de 10 M$ d'Epidemic Sound et de Rive, plafond de 500 000 exemplaires et indemnisation de 10 000 US$ d'Adobe Stock, plafond de 150 000 $ de Textures.com.

| Famille | Ressources | Lues (au moins en partie) | Illisibles |
|---|---|---|---|
| Banques d'images | 7 | Adobe Stock, Magnific, Unsplash (aide), Pexels (aide), nappy | Shutterstock, Pixabay |
| Musique, templates, motion | 13 | Envato, Motion Array, Epidemic Sound, Artlist, LottieFiles, Rive, Mister Horse, Freesound, Mixkit (partiel), Jitter (partiel), Cavalry (partiel) | aescripts, Spline |
| Éléments gratuits | 15 | 13 ressources, dont Adobe Fonts en partie | Velvetyne, Mockup World |

**Ce que la vérification change.** Le rapport rangeait les seuils de taille d'entreprise parmi cinq pièges. La lecture des conditions montre que **c'est le piège principal** : presque tous les services payants de musique, de templates et de motion imposent une offre entreprise au-delà de 50 salariés ou de 10 M$ de chiffre d'affaires. Trois autres constats s'ajoutent :
- les règles de **partage entre la banque, l'agence et l'imprimeur** sont strictes ;
- les **indemnisations sont faibles**, et souvent nulles pour un photomontage ;
- l'image des personnes n'est garantie que par les offres payantes « released ».

**Hypothèses à confirmer** (elles conditionnent le choix des offres) :
- AFG Bank Gabon compte plus de 50 salariés et réalise plus de 10 M$ de chiffre d'affaires.
- Rive et Textures.com comptent aussi les **sociétés mères et affiliées**, donc le groupe AFG.
- Cloud Communication réalise moins de 5 M$ de chiffre d'affaires.

---

## 2. Les quatre règles qui ressortent

### 2.1 Taille de l'entreprise : l'offre standard ne couvre pas la banque

| Service | Seuil lu dans les conditions | Offre requise pour la banque |
|---|---|---|
| Envato Elements | « 50 or more employees » (User Terms révisées le 10/11/2026) | Enterprise |
| Motion Array | plus de 50 salariés, diffuseurs, affichage extérieur | Business |
| Artlist | plus de 50 salariés | Max Business (399 $/mois en annuel) ou Enterprise |
| Epidemic Sound | Pro et Business exclus au-delà de 10 M$ | Business Plus (jusqu'à 25 M$, dès 100 $/mois en annuel) ou Enterprise |
| Rive | plus de 10 M$, sociétés mères et affiliées comprises | Enterprise (1 440 $ par siège et par an) |
| Textures.com | Indie < 150 000 $, Studio < 10 M$ | Corporate, sur devis |

**Côté agence :**
- **Epidemic Sound :** l'offre Business n'est ouverte à une agence que si elle réalise moins de 5 M$ **et** que ses clients réalisent moins de 50 M$.
- **Envato :** la formule « the organisation you use Envato Elements for » peut viser le client final. C'est une inférence ; il faut une confirmation écrite d'Envato.
- **Motion Array :** ses deux pages d'aide se contredisent sur le statut des agences.

### 2.2 Partage entre la banque, l'agence et l'imprimeur

- **Adobe Stock :** une agence peut transférer une licence à **un seul** client.
- **Magnific :**
  - la banque ne peut utiliser un contenu que sur **autorisation écrite** de l'agence ;
  - les abonnements sont personnels, même au sein d'un groupe.
- **Fontshare :** interdit de remettre les fichiers de police à l'agence ou à l'imprimeur, chacun télécharge sa propre copie. Les PDF d'exécution restent autorisés.
- **Ls.graphics et Pixeden :** interdit de transmettre les fichiers sources ; pas d'envoi du PSD de mockup à la banque. Chez Pixeden, un compte d'entreprise est réservé aux « direct employees ».
- **Envato :** il faut informer le client des conditions de sous-licence et ne pas livrer de fichiers sources dont l'élément peut être extrait.
- **Unsplash+ :** la licence est individuelle (une offre Teams existe).

### 2.3 Indemnisation : une protection limitée

- **Adobe Stock :** « Up to US$10,000 » sur les quatre offres individuelles.
- **Magnific :** 100 € (gratuit ou Essential), 10 000 € (Premium), 50 000 € (Plus ou Pro). Elle **exclut** :
  - le contenu généré par IA ;
  - les dommages causés par une modification, une combinaison avec d'autres éléments ou le contexte d'usage.
  
  Inférence : un photomontage publicitaire est donc presque sans protection.

### 2.4 Personnes représentées et usages sensibles

| Source | Règle lue |
|---|---|
| Magnific | Une personne reconnaissable en arrière-plan, un logo ou un événement public : usage **éditorial seulement**, donc exclu de la publicité. Interdit de montrer une personne « in a negative light ». |
| Pexels | Pas de personne identifiable « in a bad light », pas de recommandation implicite, pas de contexte politique ; le consentement peut être nécessaire. |
| Unsplash (gratuit) | Les personnes et les marques ne sont pas couvertes ; « cannot make any guarantees » sur les autorisations. |
| Unsplash+ | Contenu « model and property released », mais l'illustration de « sensitive topics » est restreinte. La définition se trouve dans des conditions non lues. |
| nappy | La CC0 couvre le droit d'auteur, pas le droit à l'image. Les auteurs peuvent retirer leurs photos. |
| Noun Project (photos) | Restreint : une personne reconnaissable dans un contenu évoquant « financial destitution, income loss ». |
| Envato | Interdit : faux témoignage ou « sensitive subjects » avec une personne issue d'une banque d'images. |
| Artlist | Sujet délicat : ne pas montrer le modèle négativement, ajouter une mention du type « Stock footage, posed by model ». |

**Diffusion TV et affichage.**
- **Adobe Stock, licence Standard :**
  - impression limitée à 500 000 exemplaires ;
  - TV autorisée si l'audience attendue reste sous 500 000 ;
  - au-delà, une photo exige la licence **Extended** (l'Enhanced ne vise que la vidéo, les templates, la 3D et le Premium).
- **Envato :** la musique est interdite à la TV, à la radio et en VOD ; les effets sonores restent autorisés.
- **Epidemic Sound :** dans le tableau officiel, la TV n'est cochée que pour l'offre Enterprise.
- **Artlist et Motion Array :** l'affichage extérieur exige une offre supérieure ou un accord.

---

## 3. Corrections au rapport du 30/11/2026

| # | Ressource | Le rapport disait | Les pages officielles disent |
|---|---|---|---|
| 1 | Adobe Stock | Plafond de 500 000 exemplaires confirmé seulement dans les conditions de 2020 | Plafond présent sur la page de licence actuelle et dans la FAQ des offres ; au-delà, licence Extended pour une photo |
| 2 | Adobe Stock | 39,99 $ = ancien prix | 39,99 $/mois = offre « 10 crédits + AI Studio » ; 29,99 $ (10 crédits) et 129,99 $ (Unlimited + AI Studio) confirmés |
| 3 | Adobe Stock | — | Ajouts : indemnisation plafonnée à 10 000 US$ ; avec Unlimited, aucune première utilisation après la fin de l'offre |
| 4 | Magnific | Magnific Originals, source de visuels | Séries générées par IA, à regarder sur la plateforme ; ni téléchargeables ni utilisables |
| 5 | Magnific | Attribution | Non requise en Premium, Plus et Pro (téléchargement pendant l'abonnement) ; obligatoire en gratuit et en Essential |
| 6 | Envato Elements | Licence par projet | Confirmé, et en plus : Enterprise obligatoire à partir de 50 salariés ; musique interdite à la TV, à la radio et en VOD |
| 7 | Motion Array | Conflit entre la FAQ et la page de licence | Conflit confirmé ; licence Business requise au-delà de 50 salariés, pour les diffuseurs et pour l'affichage extérieur |
| 8 | Epidemic Sound | Business limité aux marques sous 10 M$ | La banque n'a droit ni à Pro ni à Business : Business Plus ou Enterprise ; TV en Enterprise seulement |
| 9 | Artlist | Max Business au-delà de 50 salariés | Confirmé ; 399 $/mois en annuel ; des droits de reproduction mécanique ou d'exécution publique peuvent s'appliquer en TV |
| 10 | LottieFiles | Attribution « encouragée » ; un guide tiers la dit obligatoire | Non requise, le guide tiers se trompe. Créer ou modifier avec les services LottieFiles pour un client exige l'offre Team (24,99 $ par utilisateur et par mois, en annuel) |
| 11 | Rive | Fichiers du Marketplace en CC BY | Confirmé (CC BY 4.0) ; en plus, Enterprise obligatoire au-delà de 10 M$, sociétés mères comprises |
| 12 | Freesound | BY-NC exclut la publicité | Nuancé : la FAQ dit « can't earn any money » ; l'interdiction explicite de la publicité vise l'ancienne licence Sampling+ |
| 13 | Mixkit | Contenu « Restricted » | Concerne seulement la vidéo de stock ; texte de licence des templates non lu |
| 14 | Jitter | Pro à 12–15 $ | Pro à 15 $ en annuel, 19 $ en mensuel ; gratuit en 720p avec filigrane |
| 15 | Cavalry | Racheté par Canva ; Pro gratuit depuis le 16/04/2026 | Rachat confirmé ; gratuité de Pro **non vérifiable** (Canva écrit seulement que ce qui est gratuit le restera) ; l'URL officielle redirige vers cavalry.studio |
| 16 | Poly Haven | API commerciale sur devis | API gratuite, usage commercial compris, crédit visible demandé pour l'API seulement |
| 17 | Textures.com | Premium seulement | Indie < 150 000 $, Studio < 10 M$, Corporate au-delà, sur devis ; Indie de 13 à 29 $/mois, Studio de 119 à 199 $/mois |
| 18 | Fontshare | Pas de revente | Licence ITF Free Font License v2.0 du 17/08/2026 ; crédit facultatif ; interdit de transmettre les fichiers ; subsetting et conversion interdits sans accord écrit |
| 19 | Pixeden | Travaux pour clients compris | Non écrit dans la licence ; compte d'entreprise réservé aux salariés directs ; Regular à 9 $ et Pro à 18 $ par mois, en annuel |
| 20 | Noun Project | Crédit en gratuit | Confirmé (CC BY 3.0) ; Pro à 3,33 $/mois en annuel (prix promotionnel) ou 4,99 $ par icône ; interdit de déposer comme marque une icône non modifiée |
| 21 | Sketchfab | Licences variables | Confirmé ; licence Editorial exclue de la publicité, Standard interdite dans un logo, modèles « NoAI » ; achats désormais via Fab (conditions non lues) |
| 22 | Velvetyne | « CUTE Conditions » restrictives | Non vérifiable : le site redirige vers une page de grève |

---

## 4. Ce qui reste non vérifié

| Ressource | Point non lu | Cause |
|---|---|---|
| Shutterstock | Tout : usage sensible, licence Premier, indemnisations, prix | Protection anti-robot (DataDome) |
| Pixabay | Tout | Protection anti-robot (Cloudflare) |
| Adobe | Clauses « unflattering / controversial », exclusion des fichiers « Generated with AI », autorisations de modèle ; Adobe Fonts : clients, imprimeurs, fin d'abonnement | www.adobe.com et helpx.adobe.com refusent l'accès (Akamai) |
| Magnific | Conditions IA, politique d'usage acceptable, conditions Business | Pages hébergées sur des domaines non autorisés |
| Unsplash, Pexels | Texte même de la licence (seules les pages d'aide ont été lues) ; prix et définition des « sensitive topics » d'Unsplash+ | Protection anti-robot |
| Epidemic Sound, Mixkit, Motion Array, Jitter | Conditions juridiques complètes, licence des templates, prix, conditions de Jitter | Contenu chargé depuis des domaines non autorisés |
| aescripts, Spline, Velvetyne, Mockup World | Tout | Anti-robot, redirection ou site en grève |

Ajouter des domaines techniques (web.archive.org, domaines anti-robot) a été refusé par le service d'environnement. Ces pages se lisent facilement depuis un navigateur ordinaire.

---

## 5. Choix des sources par besoin (AFG Bank Gabon)

Recommandations tirées uniquement des clauses lues ; elles restent sous réserve des hypothèses de taille.

| Besoin | Option vérifiée | À éviter | Condition |
|---|---|---|---|
| Photo avec visage pour une publicité | Adobe Stock Standard (hors « Editorial Use Only ») ; Unsplash+ ; séance photo commandée à Libreville avec autorisations signées | Unsplash gratuit, Pexels, nappy pour des visages ; Magnific si une personne est reconnaissable en arrière-plan | Adobe : ≤ 500 000 exemplaires, TV < 500 000 spectateurs ; Unsplash+ : lire la clause « sensitive topics » avant un visuel sur la dette ou le crédit |
| Décors, textures, 3D | Poly Haven, ambientCG (CC0) | Textures.com gratuit ; Skalgubbar ; Sketchfab « Editorial » | Télécharger le fichier, pas l'aperçu, chez Poly Haven |
| Musique pour le digital | Epidemic Sound Business Plus ou Enterprise (banque) | Envato pour la TV ; Freesound BY-NC | Publier pendant l'abonnement |
| Musique pour la TV | Epidemic Sound Enterprise ; Artlist Max Business ou Enterprise | Envato (musique) | Droits de reproduction mécanique ou d'exécution publique possibles |
| Templates vidéo | Envato Enterprise (banque) ; Motion Array Business | Motion Array sans publication avant résiliation | Envato : projet terminé et livré pendant l'abonnement |
| Animations web et app | LottieFiles (animations publiques, sans crédit) ; Rive Marketplace (CC BY 4.0, avec crédit) | Rive en direct par la banque sans Enterprise | — |
| Polices | Fontshare ; Google Fonts (OFL) | Velvetyne tant que non lu | Fontshare : chaque intervenant télécharge sa copie |
| Icônes et illustrations | Lucide, Phosphor, Iconoir ; unDraw ; Open Peeps ; Blush (offre payante pour l'impression) | Noun Project gratuit sans crédit | Ne pas déposer comme marque une icône Noun Project non modifiée |
| Mockups | Ls.graphics ; Pixeden | Mockup World sans lecture de la licence de chaque créateur | Ne pas transmettre les PSD |

---

## 6. Points à valider

1. **Effectif et chiffre d'affaires** de AFG Bank Gabon et du groupe AFG, et chiffre d'affaires de Cloud Communication : ils déterminent les offres de 6 services.
2. **Envato :** l'agence est-elle soumise au seuil de 50 salariés de son client ? Confirmation écrite d'Envato.
3. **Motion Array :** quelle règle s'applique à la fin d'abonnement, la FAQ ou la page de licence ? Confirmation écrite de Motion Array.
4. **Lecture manuelle des pages bloquées** de la section 4 depuis un navigateur ordinaire, en commençant par Shutterstock et Adobe.
5. **Droit gabonais, règles COBAC/BEAC sur la publicité bancaire et droit à l'image :** hors du champ de cette passe, à voir avec le service juridique ou conformité de AFG Bank Gabon.
