# Références qui codifient les règles du design graphique (mise en page, grilles, composition, hiérarchie, typographie, couleur, print) : inventaire classé et vérifié, état au 30/11/2026

> **Date de vérification : 30/11/2026.**
> **Avertissement de méthode (à lire avant de citer) :** dans cette session, l'ouverture directe des pages (WebFetch) a été **bloquée par la configuration réseau** pour tous les hôtes testés : practicaltypography.com, www.w3.org, design-system.service.gov.uk, carbondesignsystem.com, www.systeme-de-design.gouv.fr et webtypography.net (erreur « ENOTFOUND », hôte hors des domaines autorisés de la session). Il faut autoriser ces domaines dans les réglages réseau de la session pour une vérification « page ouverte ». Toutes les vérifications ci-dessous reposent donc sur les **extraits indexés par le moteur de recherche** (URL officielle + contenu extrait), pas sur une lecture complète de la page.
>
> **Niveaux de vérification utilisés :**
> - **V2** : URL officielle trouvée et contenu confirmé par les extraits indexés de cette URL (page non ouverte en entier).
> - **V3** : confirmé seulement par des sources secondaires (catalogues de bibliothèques, libraires, articles tiers).
> - **NV** : non vérifié dans cette session (indiqué en clair et repris dans les « Gaps »).
>
> Aucune ressource n'a pu atteindre le niveau « page officielle ouverte et lue ». Les champs « catégorie », « citabilité », « limites/risques » et « meilleur usage » sont des **évaluations du chercheur** fondées sur les faits sourcés.

## Question 1 : Quelles sources en ligne sont assez autoritaires pour être citées comme origine d'une règle de mise en page, de composition, de typographie ou de couleur ?

### Takeaway
Les sources les plus solides à citer comme origine d'une règle sont : la norme W3C WCAG (contraste), les ouvrages canoniques avec édition datée (Bringhurst, Müller-Brockmann, Albers, Lexique de l'Imprimerie nationale, Perrousseaux), les organismes de normalisation print (Fogra / ECI / ICC pour l'ISO 12647-2), la documentation officielle Adobe InDesign, et les design systems publics versionnés (GOV.UK, IBM Carbon, DSFR, RGAA). NN/g et la recherche en psychologie de la perception (Gestalt) servent de fondement « recherche » pour la composition et la hiérarchie. Les plateformes de cours et les sites d'inspiration ne doivent pas être cités comme origine d'une règle.

### Cited Findings

#### Inventaire classé (rang = autorité × règles vérifiables × stabilité × utilité print + écran pour le contexte AFG Bank / Cloud Communication)

**1. W3C — WCAG 2.2, critères 1.4.3 « Contrast (Minimum) » et 1.4.6 « Contrast (Enhanced) » (+ technique G18)**
- URL officielles : https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html (non ouverte, fetch bloqué) ; technique G18 vue dans les résultats : [W3C G18 (WCAG 2.2)](https://www.w3.org/WAI/WCAG22/Techniques/general/G18.html) ; version WCAG 2.0 : [Understanding SC 1.4.3](https://w3.org/WAI/WCAG20/Understanding/contrast-minimum) ; AAA : [Understanding SC 1.4.6](https://w3c.github.io/wcag/understanding/contrast-enhanced). Vérification : **V2**.
- Règles : niveau AA = 4,5:1 pour le texte normal et 3:1 pour le « grand texte » (≥ 18 pt, ou ≥ 14 pt gras) ; niveau AAA = 7:1 et 4,5:1 — [WebAIM, Contrast and Color Accessibility](https://webaim.org/articles/contrast/) ; [W3C Understanding 1.4.6](https://w3c.github.io/wcag/understanding/contrast-enhanced).
- Le ratio ne doit pas être arrondi (4,499:1 ne satisfait pas 4,5:1) ; le seuil AA 4,5:1 compense la perte de sensibilité au contraste d'une vision d'environ 20/40 — [W3C Understanding 1.4.3 (WCAG 2.0)](https://w3.org/WAI/WCAG20/Understanding/contrast-minimum) ; [WebAIM](https://webaim.org/articles/contrast/).
- Conversions pt → px variables selon les sources (18 pt ≈ 24 px ; 14 pt ≈ 18,67 px) ; le W3C note que « 18 point » et « gras » peuvent signifier des choses différentes selon les polices — [W3C Understanding 1.4.3](https://w3.org/WAI/WCAG20/Understanding/contrast-minimum) ; [US Access Board ICT Baseline, Contrast](https://ictbaseline.access-board.gov/web-baselines/08Contrast/).
- Catégorie : règles-apprentissage (norme). Organisation : W3C / Web Accessibility Initiative. Coût : gratuit. Langue : anglais (équivalents FR : RGAA et MDN, voir n° 10 et n° 23).
- Citabilité : très élevée (organisme de normalisation, URL versionnées WCAG20 / WCAG21 / WCAG22).
- Limites/risques : conçu pour l'écran ; pour le print, ne s'applique que par analogie ; ne couvre pas les futurs modèles de contraste (WCAG 3 / APCA, non vérifiés ici).
- Meilleur usage : critère vérifiable n° 1 pour tout couple texte/fond (site web, bannières, et par extension lisibilité des roll-ups et affiches).

**2. Robert Bringhurst, *The Elements of Typographic Style* (livre) + adaptation web *The Elements of Typographic Style Applied to the Web* (webtypography.net)**
- Livre : version 4.0, Hartley & Marks, copyright 2012, publication commerciale le 15 janvier 2013, présentée comme « 20th anniversary edition » — [WorldCat OCLC 808199932](https://search.worldcat.org/title/The-elements-of-typographic-style/oclc/808199932) ; [Wikipedia](https://en.wikipedia.org/wiki/The_Elements_of_Typographic_Style) ; [Readings (ISBN 9780881792126)](https://readings.com.au/product/9780881792126/9780881792126). Une réimpression « Fourth edition (version 4.2) » datée 2016 existe — [WorldCat OCLC 967670384](https://search.worldcat.org/title/The-elements-of-typographic-style/oclc/967670384). Seule nouveauté de la v4.0 selon une critique : deux pages sur le type en métal (p. 300–301) — [Typographica](https://typographica.org/?p=10147). Vérification : **V3** (page éditeur Hartley & Marks non consultée).
- Conflit de date : 2012 (copyright, Wikipedia) contre 2013 (date de mise en vente chez les libraires) — à citer « v4.0, 2012 [2013] » ou vérifier la page de copyright de l'exemplaire.
- Règle de mesure : Smashing Magazine cite Bringhurst : 45 à 75 caractères est largement considéré comme une longueur de ligne satisfaisante ; lignes plus longues → un peu plus d'interlignage — [Smashing Magazine, 2011](https://smashingmagazine.com/2011/03/technical-web-typography-guidelines-and-techniques).
- Adaptation web : webtypography.net de Richard Rutter (crédité avec Steven Marshall, 2005) applique les principes de Bringhurst avec HTML/CSS ; la section « 2.1.2 Choose a comfortable measure » existe — [webtypography.net/2.1.2](https://webtypography.net/2.1.2) ; [456 Berea Street, 2005](https://www.456bereastreet.com/archive/200512/elements_of_typographic_style_for_the_web/) ; [e-booksdirectory](https://www.e-booksdirectory.com/details.php?ebook=7706) ; [Signal v. Noise, 14/12/2005](https://signalvnoise.com/archives2/the_elements_of_typographic_style_applied_to_the_web). Vérification du site : **V2** (contenu de la règle non extrait, page indexée « mince »).
- Catégorie : règles-apprentissage. Coût : livre payant ; webtypography.net gratuit. Langue : anglais.
- Citabilité : livre = excellente (édition, numéros de section) ; site = bonne (URL par section), mais adaptation indépendante et ancienne (2005) — statut de « compagnon officiel » non établi.
- Limites/risques : typographie latine de livre ; techniques CSS de 2005 potentiellement datées ; pas de règles orthotypographiques françaises.
- Meilleur usage : source d'autorité pour la mesure, l'interlignage, les proportions de page dans les brochures et livrets AFG ; le site web pour la transposition à l'écran.

**3. Josef Müller-Brockmann, *Grid Systems in Graphic Design / Raster Systeme für die visuelle Gestaltung* (livre)**
- Publié en 1981 à Niederteufen par Verlag Arthur Niggli (et Hastings House, New York), collection « Visual communication books » — [catalogue Texas A&M](https://catalog.library.tamu.edu/Record/in00000766105/Description) ; [LibraryThing, éditions](https://www.librarything.com/work/47312/editions). 6e édition Niggli 2008 (©1981), réimpressions récentes chez Niggli ; ISBN courant 9783721201451 — [Portobello Bookshop](https://www.theportobellobookshop.com/9783721201451) ; [Draw Down](https://draw-down.com/products/grid-systems-in-graphic-design). Format 176 p., 21 × 30 cm, bilingue anglais/allemand — [Do You Read Me?!](https://doyoureadme.de/en/products/grid-systems-in-graphic-design). Couverture composée par l'auteur sur une grille de 32 champs — [Slanted](https://www.slanted.de/?p=792761). Vérification : **V3**.
- **Correction du brief** : l'éditeur de ce livre est **Niggli**, pas Lars Müller Publishers ; aucune édition Lars Müller n'a été trouvée.
- Conflit : Monoskop indique « (1968) » dans le titre de son billet — [Monoskop](https://monoskop.org/log/?p=5768) — contre 1981 dans les catalogues ; retenir 1981 (catalogues de bibliothèques).
- Catégorie : règles-apprentissage. Coût : livre payant. Compagnon en ligne officiel : aucun trouvé. Des PDF complets circulent sur des sites universitaires ([OpenLab CityTech](https://openlab.citytech.cuny.edu/langecomd3504fa2019/files/2018/10/MullerBrockmann_Grid_Des-Phil.pdf)) : statut de droits douteux, **ne pas les citer comme source**.
- Citabilité : excellente (livre canonique, auteur nommé, édition datée).
- Limites/risques : règles explicatives (modules, champs, colonnes) mais sans valeurs « prêtes à l'emploi » pour le web responsive ; prix et disponibilité variables.
- Meilleur usage : origine de la règle de grille modulaire pour affiches, dépliants, livrets ; base théorique des grilles de design systems (n° 8, 9).

**4. Normes d'impression : Fogra, ECI (European Color Initiative), registre ICC — conditions ISO 12647-2**
- Fogra publie les données de caractérisation ; FOGRA39 est la base d'« ISO Coated v2 » — [Fogra, characterisation data](https://fogra.org/en/downloads/work-tools/characterisation-data). Vérification : **V2**.
- FOGRA51 = condition « premium coated » (support PS1) de l'ISO 12647-2:2013, offset feuilles et rotative heat-set, profil PSOcoated_v3.icc — [ICC, registre CMYK FOGRA51](https://registry.color.org/cmyk-registry/fogra51) ; [ICC, profil PSO Coated v3](https://registry.color.org/profile-registry/PSOcoated_v3) ; [ICC, FOGRA51](https://color.org/chardata/FOGRA51.xalter).
- FOGRA39 provient de la révision 2004 de l'ISO 12647-2 ; FOGRA51 et FOGRA52 (couché et non couché sans bois) peuvent être considérés comme remplaçants de FOGRA39 — [ICC, FOGRA39](https://www.color.org/chardata/FOGRA39.xalter) ; [ICC, données Fogra](https://color.org/chardata/fogra.xalter).
- ISO Coated v2 (FOGRA39) et PSO Coated v3 (FOGRA51) sont couramment utilisés comme espaces CMJN d'échange ; eciRGB_v2 est l'espace de travail RVB recommandé par l'ECI ; eciCMYK v2 (FOGRA59) est un espace d'échange CMJN mis à jour ; FOGRA60 couvre l'impression sur métal — [ECI](https://eci.org/) ; [ECI, téléchargements](https://eci.org/doku.php_id=en:downloads.html) ; [ECI, espaces de travail](https://eci.org/doku.php_id=en:colourstandards:workingcolorspaces.html) ; [ECI, offset](https://eci.org/doku.php_id=en_colorstandards_offset.html).
- Adoption de FOGRA51 jugée lente depuis 2013 (témoignage informel, anecdotique) — [Adobe Community](https://community.adobe.com/t5/photoshop-ecosystem-discussions/set-color-profile-to-isocoated-v52/m-p/10409247).
- Catégorie : règles-apprentissage (normes) + outil (profils ICC). Organisations : Fogra (institut de recherche graphique allemand), ECI, International Color Consortium. Coût : profils et données de caractérisation téléchargeables ; texte de la norme ISO 12647-2 payant (NV). Langue : anglais (allemand probable, NV).
- Citabilité : très élevée (noms de conditions normalisés, registres ICC stables).
- Limites/risques : ce sont des conditions de référence européennes ; l'imprimeur de Libreville peut travailler sur une autre condition ; les valeurs de TAC (encrage total), fonds perdus et marges ne figurent pas dans les extraits consultés.
- Meilleur usage : justifier le choix du profil de sortie CMJN (FOGRA39 ou FOGRA51) dans les PDF d'impression d'affiches, dépliants et livrets.

**5. Adobe — Guide de l'utilisateur InDesign (alignement du texte, grille de ligne de base)**
- URL : [Aligning text](https://helpx.adobe.com/indesign/using/aligning-text.html) ; [Use a baseline grid](https://helpx.adobe.com/indesign/desktop/layout-and-grid-tools/grids/use-a-baseline-grid.html) (cette seconde page n'est apparue que comme menu de navigation, contenu non vérifié). Vérification : **V2** pour « Aligning text ».
- Règles/procédures : la grille de ligne de base reflète l'interlignage du texte courant et aligne les lignes de base entre colonnes ou blocs ; réglages dans Préférences > Grilles ; régler l'incrément de la grille sur l'interlignage (ou un facteur de celui-ci) pour ne pas modifier l'interlignage ; option « Aligner uniquement la première ligne » ; le texte justifié ou centré peut sortir de la grille ; un interlignage supérieur à l'incrément repousse les lignes à la ligne de grille suivante — [Adobe, Aligning text](https://helpx.adobe.com/indesign/using/aligning-text.html) ; [Adobe Community](https://community.adobe.com/t5/indesign-discussions/align-to-baseline-grid-not-working/m-p/9056574/highlight/true) ; [CreativePro](https://creativepro.com/indesign-how-to-can-tricky-baselines-align-yes/).
- Catégorie : outil (documentation procédurale) + règles d'application. Organisation : Adobe. Coût : gratuit (logiciel payant). Langue : anglais ; version française probable sous /fr/ (NV).
- Citabilité : moyenne : deux arborescences d'URL coexistent (/indesign/using/ et /indesign/desktop/layout-and-grid-tools/), signe de restructurations du site d'aide — [Adobe, Aligning text](https://helpx.adobe.com/indesign/using/aligning-text.html) ; [Adobe, Use a baseline grid](https://helpx.adobe.com/indesign/desktop/layout-and-grid-tools/grids/use-a-baseline-grid.html).
- Limites/risques : explique le « comment », pas le « pourquoi » ; ne remplace pas une source de règle typographique.
- Meilleur usage : rendre vérifiable l'alignement sur la grille de base dans les livrets et brochures AFG.

**6. *Lexique des règles typographiques en usage à l'Imprimerie nationale* (livre, français)**
- Éditions repérées : 1971 (163 p.), 1975 (164 p.) — [Wikiwand / notice de référence](https://extension.wikiwand.com/fr/R%C3%A9f%C3%A9rence:Lexique_des_r%C3%A8gles_typographiques_en_usage_%C3%A0_l%E2%80%99Imprimerie_nationale) ; 3e édition 1990 (196 p.) et impression 2002, ISBN 978-2-7433-0482-9 — [Bibliothèques numériques de la Défense](https://bibliotheques-numeriques.defense.gouv.fr/impression/document/ffe40332-22c6-4061-9c6b-0d03a04328ef) ; [Open Library](https://openlibrary.org/isbn/2743304820) ; 8e édition datée du 1er mars 2017 (notice de bibliothèque, selon le résumé de recherche). Vérification : **V3**.
- Conflit : l'impression 2002 est étiquetée tantôt « 3e », tantôt « 5e édition » selon les notices — citer avec ISBN.
- Catégorie : règles-apprentissage. Organisation : Imprimerie nationale (imprimeur de l'État français). Coût : livre payant. Langue : **français**.
- Citabilité : très élevée en contexte francophone (référence institutionnelle, ISBN) ; listé dans la bibliographie officielle de l'OQLF — [OQLF, Bibliographie sur la typographie](https://vitrinelinguistique.oqlf.gouv.qc.ca/24772/la-typographie/bibliographie-sur-la-typographie).
- Limites/risques : règles orthotypographiques (ponctuation, capitales, abréviations…), pas de règles de grille ou de couleur ; numérotation des éditions confuse.
- Meilleur usage : arbitre des règles de typographie française dans les textes AFG (brochures, rapports, site).

**7. Matthew Butterick, *Butterick's Practical Typography* (livre en ligne)**
- URL : [practicaltypography.com](https://practicaltypography.com/) ; [Summary of key rules](https://practicaltypography.com/summary-of-key-rules.html) ; [Typography in ten minutes](https://practicaltypography.com/typography-in-ten-minutes.html). Vérification : **V2** (règle de longueur de ligne).
- Règle : longueur de ligne moyenne de 45 à 90 caractères espaces compris, ou 2 à 3 alphabets en minuscules ; la largeur s'établit généralement par les marges — [Butterick, Line length](https://practicaltypography.com/line-length.html). Même contenu dans *Typography for Lawyers* — [typographyforlawyers.com](https://typographyforlawyers.com/line-length.html).
- Accès : décrit comme livre en ligne gratuit (source secondaire) — [echai.ventures](https://echai.ventures/startingup/r/butterick-s-practical-typography--r-butterick-s-practical-typography).
- Catégorie : règles-apprentissage. Langue : anglais.
- Citabilité : bonne (auteur nommé, une URL par règle) ; dates de mise à jour des pages non vérifiées.
- Limites/risques : point de vue d'un auteur unique, orienté documents anglophones (ponctuation anglaise) ; les valeurs d'interlignage et de corps n'ont pas pu être vérifiées ici (voir Gaps).
- Meilleur usage : check-list rapide de lisibilité pour documents bureautiques, rapports, pages web.

**8. GOV.UK Design System (Government Digital Service, Royaume-Uni)**
- URL : [Type scale](https://design-system.service.gov.uk/styles/type-scale) ; [Using the updated type scale](https://design-system.service.gov.uk/get-started/new-type-scale) ; [Paragraphs](https://design-system.service.gov.uk/styles/paragraphs). Vérification : **V2**.
- Règles : l'échelle typographique est un ensemble de tailles et d'interlignages testés pour la lisibilité ; chaque point de l'échelle a un interlignage multiple de 5 px (rythme vertical) ; la version grand écran s'applique au-delà du point de rupture tablette de 640 px ; sur grand écran l'échelle va de 16 à 80 px ; le point 14 a été supprimé dans GOV.UK Frontend 6.0.0 — [GOV.UK Type scale](https://design-system.service.gov.uk/styles/type-scale) ; [GOV.UK new type scale](https://design-system.service.gov.uk/get-started/new-type-scale).
- Historique documenté par l'équipe (billets datés) — [Design Notes, 12/12/2022](https://designnotes.blog.gov.uk/2022/12/12/making-the-gov-uk-frontend-typography-scale-more-accessible) ; [Design Notes, 19/02/2018](https://designnotes.blog.gov.uk/2018/02/19/developing-new-typography-and-spacing-for-gov-uk-frontend/).
- Catégorie : règles-apprentissage. Coût : gratuit. Langue : anglais. Licence : NV.
- Citabilité : très élevée (institution publique, versions logicielles numérotées, billets datés).
- Limites/risques : écran uniquement ; aucune règle de longueur de ligne en caractères trouvée dans les extraits.
- Meilleur usage : modèle d'échelle typographique responsive pour le site web de la banque.

**9. IBM Carbon Design System / IBM Design Language — « 2x Grid »**
- URL : [Carbon 2x Grid overview](https://carbondesignsystem.com/elements/2x-grid/overview/) ; [Carbon 2x Grid usage](https://carbondesignsystem.com/elements/2x-grid/usage/) ; [IBM Design Language, 2x grid](https://ibm.com/design/language/2x-grid). Vérification : **V2**.
- Règles : grille « Wide » par défaut = 16 colonnes, gouttières de 32 px (16 px de chaque côté de la colonne) à tous les points de rupture ; modes « Narrow » (16 px) et « Condensed » (1 px) ; unité de base = « mini unit » de 8 px dont les multiples définissent colonnes, rangées, marges et padding ; la taille de la mini unit peut varier selon le support et la distance de lecture — [Carbon 2x Grid usage](https://carbondesignsystem.com/elements/2x-grid/usage/) ; [IBM Design Language](https://ibm.com/design/language/2x-grid) ; [Carbon v10 implementation](https://v10.carbondesignsystem.com/guidelines/2x-grid/implementation). En v11, la grille repose sur CSS Grid — [@carbon/layout, npm](https://npmjs.com/package/@carbon/layout).
- Catégorie : règles-apprentissage. Organisation : IBM. Coût : gratuit. Langue : anglais. Licence : NV.
- Citabilité : élevée (versions v10/v11 en ligne, paquets npm versionnés).
- Limites/risques : conçu pour des interfaces produit ; valeurs en px.
- Meilleur usage : grille 8 px et 16 colonnes pour le site ; la notion de « mini unit dépendant du support » peut se transposer en module mm pour le print (inférence).

**10. RGAA 4.1.2 — Référentiel général d'amélioration de l'accessibilité (France)**
- URL : [RGAA v4.1.2 (document officiel .odt)](https://accessibilite.numerique.gouv.fr/doc/RGAA-v4.1.2.odt) ; table de correspondance [RGAA 4 vs WCAG 2.1 (design.numerique.gouv.fr)](https://design.numerique.gouv.fr/assets/pdf/RGAA4_vs_WCAG2.1.pdf). Vérification : **V2**.
- Règle : le critère 3.2 (« le contraste entre la couleur du texte et la couleur de son arrière-plan est-il suffisamment élevé ? ») correspond au critère WCAG 1.4.3 (AA) — [RGAA 4 vs WCAG 2.1](https://design.numerique.gouv.fr/assets/pdf/RGAA4_vs_WCAG2.1.pdf). La version 4.1.2 regroupe les trois premiers errata de la 4.1 sans invalider les audits antérieurs (résumé de recherche sur la page officielle).
- Catégorie : règles-apprentissage (référentiel légal français). Organisation : administration numérique de l'État français. Coût : gratuit. Langue : **français**.
- Citabilité : très élevée (référentiel versionné).
- Limites/risques : obligation légale en France seulement ; libellé exact et cas particuliers du critère 3.2 non extraits.
- Meilleur usage : version française citable des seuils WCAG pour un public francophone (clients, direction communication).

**11. Nielsen Norman Group (NN/g) — recherche sur la lecture à l'écran et la Gestalt**
- F-pattern : étude oculométrique de 232 utilisateurs sur des milliers de pages ; le motif dominant a trois composantes (deux balayages horizontaux et un balayage vertical à gauche) ; c'est une forme approximative, parfois en « E » — [NN/g, F-Shaped Pattern For Reading Web Content](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/) ; [NN/g, article original](https://nngroup.com/articles/f-shaped-pattern-reading-web-content-discovered/). Vérification : **V2**.
- Mise à jour : le motif en F persiste sur ordinateur et mobile ; ce n'est pas le seul motif ; un bon design peut l'éviter ; c'est le motif par défaut en l'absence de repères forts ; il s'inverse dans les langues lues de droite à gauche — [NN/g, F-Shaped Pattern… Misunderstood, But Still Relevant](https://www.nngroup.com/articles/f-shaped-pattern-reading-web-content/).
- Gestalt : principe de « région commune » (les éléments dans un même contour sont perçus comme un groupe) — [NN/g, vidéo Common Region](https://www.nngroup.com/videos/common-region-gestalt/).
- Catégorie : règles-apprentissage (fondées sur la recherche). Coût : articles gratuits (rapports et formations payants : NV). Langue : anglais.
- Citabilité : élevée (articles datés, études décrites).
- Limites/risques : centré sur le web ; ne pas généraliser le F-pattern au print ; crédentials des fondateurs non vérifiés dans cette session.
- Meilleur usage : justifier la hiérarchie des pages web et des visuels réseaux sociaux (titres, intertitres, premières lignes).

**12. Josef Albers, *Interaction of Color* (livre) + application iPad officielle**
- Première publication 1963 ; application iPad 2013 pour les 50 ans, réalisée par Yale University Press et la Josef and Anni Albers Foundation (développement Potion), avec le texte complet, plus de 125 études de couleur et des vidéos d'archives d'Albers enseignant à Yale — [Yale News, 25/07/2013](https://news.yale.edu/2013/07/25/art-book-ipad-app-josef-albers-classic-work-undergoes-magical-transformation) ; [Fast Company](https://www.fastcompany.com/1673122/a-bible-of-color-theory-is-now-an-app). Vérification : **V3**.
- Édition imprimée du 50e anniversaire (2013), préface de Nicholas Fox Weber — [Neue Galerie](https://shop.neuegalerie.org/products/interaction-of-color-revised-and-expanded-edition) ; une autre boutique attribue cette édition à un autre éditeur — [Art Institute of Chicago shop](https://shop.artic.edu/products/285633) (conflit d'attribution signalé).
- Catégorie : règles-apprentissage (perception de la couleur, relativité des couleurs). Coût : livre et application payants. Langue : anglais.
- Citabilité : excellente pour le livre ; disponibilité actuelle de l'application NV.
- Limites/risques : méthode expérimentale, pas de valeurs chiffrées ; ne traite ni du contraste d'accessibilité ni de la gestion des couleurs print.
- Meilleur usage : fonder les choix de couleurs voisines (couleurs de marque AFG sur fonds variés) et former l'œil.

**13. Yves Perrousseaux, *Règles de l'écriture typographique du français* (livre, français)**
- 10e édition revue et augmentée, 2020, Atelier Perrousseaux ; 25 € chez Eyrolles ; auteur (1940–2011) fondateur de la maison — [Eyrolles, Yves Perrousseaux](https://www.eyrolles.com/Accueil/Auteur/yves-perrousseaux-197/) ; [Luc Devroye, notice](https://luc.devroye.org/fonts-24645.html). Vérification : **V3**.
- Catégorie : règles-apprentissage. Coût : livre payant. Langue : **français**.
- Citabilité : élevée (auteur, édition, éditeur spécialisé).
- Limites/risques : site éditeur non vérifié ; orthotypographie, pas de grille ni de couleur.
- Meilleur usage : complément moderne au Lexique de l'Imprimerie nationale.

**14. DSFR — Système de Design de l'État français + Marque de l'État (typographie)**
- URL : https://www.systeme-de-design.gouv.fr/ (pages « typographie » et « grille et points de rupture » non ouvertes) ; [info.gouv.fr, La typographie (Marque de l'État)](https://www.info.gouv.fr/marque-de-letat/la-typographie). Vérification : **V2**.
- Faits : Marianne et Spectral sont les polices officielles ; Marianne est réservée à l'État ; Spectral sert de complément ; Arial est autorisée en substitution pour la bureautique uniquement — [info.gouv.fr, La typographie](https://www.info.gouv.fr/marque-de-letat/la-typographie) ; [README @codegouvfr/react-dsfr](https://unpkg.com/@codegouvfr/react-dsfr@1.14.4/dsfr/core/README.md). Licence MIT ; consacré par la circulaire n° 6411-SG du 7 juillet 2023 ; usage destiné aux sites en .gouv.fr — [DSFR, conditions générales d'utilisation](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants).
- Valeurs de grille (576/768/992/1248 px, largeur max 1200 px) seulement données par un guide tiers qui dit lui-même ne pas reproduire la grille officielle — [open-design.ai](https://open-design.ai/design-system-assets/DESIGN-dsfr.md) : **non confirmées**.
- Catégorie : règles-apprentissage. Coût : gratuit. Langue : **français**.
- Citabilité : très élevée (institutionnel, versionné).
- Limites/risques : **Marianne et le DSFR sont réservés à l'État français** : à utiliser comme modèle de méthode (charte, tokens, accessibilité), jamais comme habillage d'AFG Bank.
- Meilleur usage : exemple francophone complet de design system et de charte typographique institutionnelle.

**15. Google Fonts Knowledge**
- URL : [fonts.google.com/knowledge](https://fonts.google.com/knowledge/topics) ; module [Using type](https://fonts.google.com/knowledge/using_type) ; [Choosing type](https://fonts.google.com/knowledge/choosing_type). Vérification : **V2** (structure ; contenu des leçons non extrait).
- Faits : plus de 30 leçons en trois modules (Introducing Type, Choosing Type, Using Type) et plus de 100 définitions de glossaire — [Material Design blog, 07/12/2021](https://m2.material.io/blog/google-fonts-knowledge). Le module « Using type » contient des leçons sur le choix de l'interlignage et sur la mesure / longueur de ligne — [Google Fonts, Using type](https://fonts.google.com/knowledge/using_type).
- Catégorie : règles-apprentissage. Organisation : Google Fonts. Coût : gratuit. Langue : anglais (interface multilingue ; traduction FR des leçons NV).
- Citabilité : bonne (URL par leçon) ; auteurs des leçons NV.
- Limites/risques : orienté écran et polices Google.
- Meilleur usage : formation rapide de l'équipe ; glossaire de référence.

**16. Jean-Pierre Lacroux, *Orthotypographie* (dictionnaire, français, en ligne)**
- Deux volumes PDF (A–F, G–Z) sous licence Creative Commons, hébergés sur une page universitaire (LORIA) — [Orthotypographie A–F](https://homepages.loria.fr/dmery/cours/typo/orthotypo-A4-A-F.pdf) ; [Orthotypographie G–Z](https://homepages.loria.fr/dmery/cours/typo/orthotypo-A4-G-Z.pdf). Lacroux (1947–2002) ; un hommage *Typographique tombeau de Jean-Pierre Lacroux* (2003) existe (résumé de recherche). Vérification : **V2**.
- Catégorie : règles-apprentissage. Coût : gratuit. Langue : **français**.
- Citabilité : moyenne (auteur nommé, mais hébergement sur page personnelle ; site d'origine orthotypographie.fr : statut NV).
- Limites/risques : ouvrage posthume, ton argumentatif ; stabilité de l'URL.
- Meilleur usage : trancher un point d'orthotypographie gratuitement.

**17. WebAIM Contrast Checker (outil)**
- Outil gratuit qui compare couleur de texte et de fond et indique la conformité WCAG AA/AAA, avec curseurs de luminosité ; outil séparé « Link Contrast Checker » — [WebAIM, Evaluating contrast](https://webaim.org/articles/contrast/evaluating) ; [Université de Washington](https://washington.edu/accesstech/websites/contrast). Vérification : **V2**.
- Catégorie : outil. Coût : gratuit. Langue : anglais.
- Citabilité : moyenne (outil, cite la règle W3C sans en être la source).
- Meilleur usage : contrôle rapide d'un couple de couleurs de la charte.

**18. Adobe Color (outils d'accessibilité : contrast checker, color blind safe)**
- URL : [Adobe Color, Contrast analyzer](https://color.adobe.com/create/color-contrast-analyzer). Saisie de couleurs ou import de capture ; propose par défaut des couples pour 3:1, 4,5:1 et 7:1 ; outil « color blind safe » pour repérer les conflits d'une palette — [Adobe Color](https://color.adobe.com/create/color-contrast-analyzer) ; [Adobe Design, Inclusive palettes with Adobe Color](https://adobe.design/ideas/inclusive-palettes-with-adobe-color) ; [Adobe Blog, 20/05/2021](https://blog.adobe.com/en/publish/2021/05/20/why-is-color-accessibility-important). Vérification : **V2**.
- Catégorie : outil. Coût : gratuit (compte Adobe pour l'enregistrement : NV). Langue : anglais (FR NV).
- Limites/risques : outil, pas source de règle ; le test daltonisme porte sur les conflits de palette, pas sur les ratios.
- Meilleur usage : construire une palette AFG accessible et l'exporter vers Illustrator / InDesign.

**19. Material Design (Google) — M3 non vérifié**
- Le moteur de recherche n'a renvoyé **aucune page m3.material.io**. Seules des valeurs des versions antérieures sont confirmées : grille 4 colonnes à 360 dp, 8 colonnes à 600 dp — [material.io guidelines, layout structure](https://material.io/guidelines/layout/structure.html) ; grille 12 colonnes, marges et gouttières de 8, 16, 24 ou 40 dp (M1) — [m1.material.io](https://m1.material.io/layout/responsive-ui.html) ; 40 à 60 caractères par ligne pour le corps de texte anglais (M2) — [Material, Understanding typography](https://material.io/design/typography/understanding-typography.html). Vérification : **V2 pour M1/M2, NV pour M3**.
- Catégorie : règles-apprentissage. Coût : gratuit.
- Limites/risques : ne pas citer des valeurs M1/M2 comme règles M3 ; spécifique aux interfaces Android/web.

**20. Recherche académique sur la Gestalt (perception)**
- Wagemans et al. (2012), « A Century of Gestalt Psychology in Visual Perception I: Perceptual Grouping and Figure-Ground Organization » — [PubMed Central PMC3482144](https://pmc.ncbi.nlm.nih.gov/articles/PMC3482144) ; [ResearchGate](https://researchgate.net/profile/Michael-Kubovy/publication/230587594_A_Century_of_Gestalt_Psychology_in_Visual_Perception_I_Perceptual_Grouping_and_Figure-Ground_Organization/links/00b7d525ff3a85b71f000000/A-Century-of-Gestalt-Psychology-in-Visual-Perception-I-Perceptual-Grouping-and-Figure-Ground-Organization.pdf). Vérification : **V2**.
- Chronique *Nature Methods* : les groupements par similarité et proximité sont « lâches », ceux par connexion et enclosure forment un tout unifié — [Nature Methods, nmeth1110-863](https://www.nature.com/nmeth/journal/v7/n11/full/nmeth1110-863.html).
- Proximité : les éléments proches se groupent — [Oxford University Press, Wolfe, Gestalt Grouping Principles](https://learninglink.oup.com/public/files/cdn/wolfe4e/wa04.01.html).
- Catégorie : règles-apprentissage (recherche primaire). Coût : gratuit (PMC). Langue : anglais.
- Limites/risques : textes académiques, peu opérationnels ; à citer comme fondement, pas comme check-list.

**21. Laws of UX (Jon Yablonski) — site + livre**
- Livre 2e édition, O'Reilly, janvier 2024, ISBN 9781098146962 ; couvre loi de Fitts, de Jakob, de Hick, éthique ; renforce le lien avec les concepts de psychologie — [O'Reilly, Laws of UX 2nd ed.](https://oreilly.com/library/view/laws-of-ux/9781098146955) ; [lawsofux.com/book](https://lawsofux.com/book). Vérification : **V2**.
- Catégorie : règles-apprentissage / inspiration. Coût : site gratuit, livre payant. Langue : anglais.
- Limites/risques : vulgarisation UX ; remonter aux études primaires pour citer une « loi ».

**22. Atlassian Design System**
- Fondations : tokens, couleur, espacement, typographie ; page Grid en bêta ; tokens typographiques = famille, taille, graisse, interlignage ; anciens systèmes typographiques dépréciés, supportés jusqu'en janvier 2026 ; couleurs appliquées par tokens — [Atlassian, Foundations](https://atlassian.design/foundations) ; [Atlassian, Typography](https://atlassian.design/foundations/typography) ; [Atlassian, Color](https://www.atlassian.design/foundations/color) ; [Atlassian, Design tokens](https://atlassian.design/foundations/tokens/design-tokens/). Vérification : **V2**.
- Catégorie : règles-apprentissage. Coût : gratuit. Langue : anglais.
- Limites/risques : interfaces SaaS ; pages bêta ; échelle 12–32 px et grille 8 px rapportées seulement par des tiers (non confirmées).

**23. Explications en français/anglais des règles WCAG : MDN (Mozilla) et web.dev (Google)**
- MDN en français, « Contraste de la couleur » : 4,5:1 pour le texte normal, 3:1 pour le texte ≥ 18 pt ou 14 pt gras — [MDN fr](https://developer.mozilla.org/fr/docs/Web/Accessibility/Understanding_WCAG/Perceivable/Contraste_de_la_couleur). Version FR web.dev — [web.dev, Accessibilité aux couleurs et au contraste](https://web.dev/articles/color-and-contrast-accessibility?hl=fr).
- web.dev Learn Design : 45 à 75 caractères pour un texte sur une colonne ; lignes courtes = interlignage plus grand possible, mais un grand interlignage sur des lignes longues gêne le retour à la ligne — [web.dev, Typography](https://web.dev/learn/design/typography).
- Catégorie : règles-apprentissage (vulgarisation de normes). Coût : gratuit. Langue : **français** (MDN, web.dev ?hl=fr) et anglais.
- Limites : sources secondaires ; citer le W3C comme origine.

**24. OQLF — Vitrine linguistique : bibliographie sur la typographie (Québec, français)**
- Page officielle de l'Office québécois de la langue française recensant les ouvrages de typographie française — [OQLF](https://vitrinelinguistique.oqlf.gouv.qc.ca/24772/la-typographie/bibliographie-sur-la-typographie). Vérification : **V2**.
- Catégorie : règles-apprentissage (orientation bibliographique). Coût : gratuit. Langue : **français**.
- Limites : usages québécois parfois différents de l'usage de France (NV) ; bibliographie, pas règles.

**25. Typewolf (Jeremiah Shoaf)**
- Jeremiah Shoaf est designer, développeur et curateur de Typewolf ; produits : « Flawless Typography Checklist » (référence visuelle interactive avec section choix et association de polices) et « Type Pairing Lookbooks » vendus en PDF (12 palettes d'association par lookbook) — [Typewolf, Checklist](https://typewolf.com/checklist) ; [Typewolf, Lookbooks](https://typewolf.com/lookbooks) ; [Gumroad Typewolf](https://typewolf.gumroad.com) ; [Shopify Partners](https://www.shopify.com/partners/blog/font-pairing). Vérification : **V2**.
- Catégorie : inspiration. Coût : site gratuit, produits payants. Langue : anglais.
- Limites/risques : curation personnelle et commerciale, non normative ; orientée web.

**26. Domestika (cours payants)**
- Exemples : *Creative Typesetting for Editorial Projects* (Fraser Muggeridge) — mise en page éditoriale prête à imprimer, épreuves ; *Editorial Design: Think Like a Designer* (Enric Jardí) — choix des polices, hiérarchie, colonnes ; *Basic Principles of Typographic Design* — modules et grille ; *Basics of Typography from A to Z* (Álvaro Franca) — [Domestika, Muggeridge](https://www.domestika.org/en/courses/2429-creative-typesetting-for-editorial-projects) ; [Domestika, Jardí](https://www.domestika.org/en/courses/4149-editorial-design-think-like-a-designer) ; [Domestika, Basic Principles](https://d2ycj993f2qxkw.cloudfront.net/en/courses/356-basic-principles-of-typographic-design) ; [Domestika, Franca](https://www.domestika.org/en/courses/1591-basics-of-typography-from-a-to-z). Vérification : **V2**.
- Catégorie : apprentissage (non citable comme origine de règle). Coût : payant. Langue : cours multilingues (FR NV).

**27. LinkedIn Learning (ex-Lynda.com)**
- Le cours « Designing with Grids in InDesign » existe (chapitre sur les options « First Baseline » plutôt que le verrouillage sur la grille de base) — [Lynda.com / LinkedIn Learning](https://www.lynda.com/InDesign-tutorials/Using-First-Baseline-options-instead-locking-baseline-grid/5038205/2222131-4.html). Vérification : **V3** (URL Lynda héritée) ; auteur et prix NV.
- Catégorie : apprentissage. Coût : abonnement payant (NV).

**28. Skillshare**
- Cours « Building a typographic grid and designing a clean and modern layout » (Magaly Valette) : création pas à pas d'une grille typographique précise dans InDesign (marges, gouttières) — [Class Central](https://classcentral.com/course/skillshare-building-a-typographic-grid-and-designing-a-clean-and-modern-layout-82639). Vérification : **V3**.
- Catégorie : apprentissage. Coût : abonnement (NV).

### Inferences
- Pour qu'une IA (skill) cite l'origine d'une règle, la hiérarchie de confiance recommandée est : norme (W3C WCAG, ISO 12647-2 via Fogra/ICC, RGAA) > livre canonique daté (Bringhurst, Müller-Brockmann, Albers, Imprimerie nationale, Perrousseaux) > design system institutionnel versionné (GOV.UK, Carbon, DSFR, Atlassian) > recherche (NN/g, Gestalt) > guide d'auteur unique (Butterick, Google Fonts Knowledge) > outils (WebAIM, Adobe Color) > inspiration et cours (Typewolf, Domestika, LinkedIn Learning, Skillshare).
- Le brief associait *Grid Systems* à Lars Müller Publishers : les catalogues de bibliothèques donnent Niggli. Une skill IA qui citerait « Lars Müller » pour ce livre produirait une référence fausse.
- Pour le contexte AFG Bank (institution bancaire, communication francophone), le noyau le plus utile est : WCAG/RGAA (écran), Fogra/ECI (print), Imprimerie nationale/Perrousseaux/Lacroux (texte français), Bringhurst/Müller-Brockmann (composition), InDesign (exécution).

### Gaps
- Aucune page n'a pu être ouverte directement (WebFetch bloqué) ; toutes les vérifications sont de niveau V2/V3. À refaire après autorisation des domaines.
- Material Design 3 (m3.material.io) : aucune valeur M3 de grille, marges ou échelle typographique n'a pu être vérifiée.
- Non vérifiés dans cette session : Coolors, Adobe Fonts / ressources d'apprentissage typographique Adobe, The Futur, page éditeur Hartley & Marks, page Yale University Press, éventuelle édition Lars Müller, disponibilité actuelle de l'application *Interaction of Color* sur l'App Store (un prix de 9,99 $ en 2013 est rapporté par une critique non identifiée précisément).
- Crédentials non vérifiés ici : Matthew Butterick, fondateurs de NN/g, statut institutionnel de WebAIM, auteurs des leçons Google Fonts Knowledge, auteur du cours LinkedIn Learning.
- Licences des design systems GOV.UK, Carbon : non vérifiées.
- Faits marqués « selon le résumé de recherche » (8e édition 2017 du Lexique de l'Imprimerie nationale ; prix 21,95 $ de l'édition Albers 2013 ; regroupement des errata dans le RGAA 4.1.2 ; hommage à Lacroux de 2003) : l'URL exacte de la notice n'a pas été isolée ; à revérifier avant citation.

## Question 2 : Quelles sources transforment les règles en critères vérifiables (longueur de ligne, interlignage, ratios de contraste, modules de grille, marges print) ?

### Takeaway
Les critères chiffrés vérifiés proviennent surtout du W3C (contraste), de Butterick et de Bringhurst/web.dev/Material (longueur de ligne), de GOV.UK et IBM Carbon (échelle typographique, grille, unité de base) et de Fogra/ICC/ECI (conditions d'impression). Les valeurs d'interlignage, de marges print, de fonds perdus et d'encrage total n'ont pas pu être vérifiées dans cette session.

### Cited Findings
**Longueur de ligne (mesure)**
- 45–90 caractères espaces compris, ou 2–3 alphabets minuscules — [Butterick, Line length](https://practicaltypography.com/line-length.html).
- 45–75 caractères (Bringhurst, cité) — [Smashing Magazine, 2011](https://smashingmagazine.com/2011/03/technical-web-typography-guidelines-and-techniques) ; 45–75 caractères pour une colonne unique — [web.dev, Typography](https://web.dev/learn/design/typography).
- 40–60 caractères pour le corps de texte anglais (Material M2) — [Material, Understanding typography](https://material.io/design/typography/understanding-typography.html).
- Lignes plus longues → un peu plus d'interlignage ; lignes plus courtes → un peu moins — [Smashing Magazine, 2011](https://smashingmagazine.com/2011/03/technical-web-typography-guidelines-and-techniques) ; [web.dev](https://web.dev/learn/design/typography).

**Contraste**
- AA : 4,5:1 (texte normal), 3:1 (≥ 18 pt ou ≥ 14 pt gras) ; AAA : 7:1 et 4,5:1 ; pas d'arrondi — [W3C Understanding 1.4.3](https://w3.org/WAI/WCAG20/Understanding/contrast-minimum) ; [W3C Understanding 1.4.6](https://w3c.github.io/wcag/understanding/contrast-enhanced) ; [WebAIM](https://webaim.org/articles/contrast/).
- Correspondance FR : RGAA critère 3.2 ↔ WCAG 1.4.3 — [RGAA 4 vs WCAG 2.1](https://design.numerique.gouv.fr/assets/pdf/RGAA4_vs_WCAG2.1.pdf).
- Outils de contrôle : [WebAIM Contrast Checker](https://webaim.org/articles/contrast/evaluating) ; [Adobe Color Contrast analyzer](https://color.adobe.com/create/color-contrast-analyzer) (suggestions 3:1, 4,5:1, 7:1).

**Grilles et rythme vertical**
- 16 colonnes, gouttières 32 px (Wide), 16 px (Narrow), 1 px (Condensed), mini unit 8 px — [Carbon 2x Grid](https://carbondesignsystem.com/elements/2x-grid/usage/) ; [IBM Design Language](https://ibm.com/design/language/2x-grid).
- Interlignages multiples de 5 px ; échelle 16–80 px sur grand écran ; rupture tablette 640 px — [GOV.UK Type scale](https://design-system.service.gov.uk/styles/type-scale).
- Material ancien : 4 colonnes à 360 dp, 8 colonnes à 600 dp — [material.io guidelines](https://material.io/guidelines/layout/structure.html).
- Grille de ligne de base InDesign : incrément = interlignage du texte courant (ou un facteur) ; un interlignage supérieur à l'incrément saute à la ligne suivante — [Adobe, Aligning text](https://helpx.adobe.com/indesign/using/aligning-text.html) ; [Adobe Community](https://community.adobe.com/t5/indesign-discussions/align-to-baseline-grid-not-working/m-p/9056574/highlight/true).
- Grille modulaire : *Grid Systems* traite de l'éventail et de l'usage correct des grilles — [catalogue Texas A&M](https://catalog.library.tamu.edu/Record/in00000766105/Description) ; valeurs chiffrées du livre non extraites.

**Print / gestion des couleurs**
- Couché premium offset : FOGRA51 / PSO Coated v3 (ISO 12647-2:2013) ; ancienne référence FOGRA39 / ISO Coated v2 (révision 2004) ; FOGRA52 pour le non couché sans bois — [ICC FOGRA51](https://registry.color.org/cmyk-registry/fogra51) ; [ICC FOGRA39](https://www.color.org/chardata/FOGRA39.xalter) ; [ICC données Fogra](https://color.org/chardata/fogra.xalter) ; [Fogra](https://fogra.org/en/downloads/work-tools/characterisation-data).
- Espace de travail RVB eciRGB_v2 ; espace d'échange eciCMYK v2 (FOGRA59) — [ECI, téléchargements](https://eci.org/doku.php_id=en:downloads.html) ; [ECI, espaces de travail](https://eci.org/doku.php_id=en:colourstandards:workingcolorspaces.html).

### Inferences
- Une skill IA peut transformer ces valeurs en contrôles automatiques : ratio de contraste ≥ 4,5:1 (≥ 3:1 au-dessus de 18 pt / 14 pt gras), mesure entre 45 et 75 caractères (tolérance jusqu'à 90 selon Butterick), incrément de grille de base = interlignage, profil de sortie CMJN déclaré (FOGRA39 ou FOGRA51 selon l'imprimeur), multiples d'une unité de base (8 px écran ; à définir en mm pour le print).
- Les fourchettes de mesure divergent (40–60, 45–75, 45–90) : la skill doit citer la source de la fourchette utilisée plutôt que de présenter une valeur « universelle ».

### Gaps
- Interlignage recommandé chiffré (par ex. pourcentage du corps) : non vérifié (pages Butterick non ouvertes).
- Corps de texte minimal print/écran, marges de page, fonds perdus (par ex. 3 mm), zones de sécurité, encrage total (TAC), résolution des images : aucune source officielle vérifiée dans cette session.
- WCAG 1.4.11 (contraste des éléments non textuels) et statut WCAG 3 / APCA en 2026 : non vérifiés.
- Longueur de ligne dans GOV.UK et valeurs de grille du DSFR : non trouvées ou non confirmées.

## Question 3 : Lesquelles sont gratuites et stables, lesquelles sont payantes ?

### Takeaway
Les normes et design systems publics (W3C, RGAA, GOV.UK, Carbon, DSFR, Atlassian), les guides en ligne (Butterick, webtypography.net, Google Fonts Knowledge, NN/g articles, Laws of UX site, Lacroux) et les outils (WebAIM, Adobe Color, profils Fogra/ECI/ICC) sont gratuits. Les ouvrages canoniques, l'application Albers, les produits Typewolf, les plateformes de cours et le texte de la norme ISO sont payants.

### Cited Findings
**Gratuits et stables (URL versionnées ou institutionnelles)**
- W3C WCAG (URL versionnées WCAG20/21/22) — [W3C G18 WCAG 2.2](https://www.w3.org/WAI/WCAG22/Techniques/general/G18.html) ; [W3C Understanding 1.4.3 WCAG 2.0](https://w3.org/WAI/WCAG20/Understanding/contrast-minimum).
- RGAA 4.1.2 (document officiel téléchargeable) — [accessibilite.numerique.gouv.fr](https://accessibilite.numerique.gouv.fr/doc/RGAA-v4.1.2.odt).
- GOV.UK Design System, avec versions de GOV.UK Frontend (6.0.0, 6.1.0) — [GOV.UK new type scale](https://design-system.service.gov.uk/get-started/new-type-scale) ; [govuk-frontend 6.1.0](https://cdn.jsdelivr.net/npm/govuk-frontend@6.1.0/dist/govuk/settings/_typography-responsive.scss).
- IBM Carbon (sites v10 et v11 en ligne) — [Carbon v10](https://v10.carbondesignsystem.com/guidelines/2x-grid/implementation) ; [Carbon](https://carbondesignsystem.com/elements/2x-grid/overview/).
- DSFR, licence MIT — [DSFR, CGU](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants).
- Butterick (livre en ligne gratuit, selon source secondaire) — [echai.ventures](https://echai.ventures/startingup/r/butterick-s-practical-typography--r-butterick-s-practical-typography).
- Lacroux, *Orthotypographie*, licence Creative Commons — [PDF A–F](https://homepages.loria.fr/dmery/cours/typo/orthotypo-A4-A-F.pdf).
- Google Fonts Knowledge — [Material blog, 2021](https://m2.material.io/blog/google-fonts-knowledge).
- Données Fogra et profils ECI/ICC téléchargeables — [Fogra](https://fogra.org/en/downloads/work-tools/characterisation-data) ; [ECI, téléchargements](https://eci.org/doku.php_id=en:downloads.html) ; [ICC registry](https://registry.color.org/profile-registry/).
- Outils : WebAIM — [WebAIM](https://webaim.org/articles/contrast/evaluating) ; Adobe Color — [Adobe Color](https://color.adobe.com/create/color-contrast-analyzer).

**Payants**
- *Règles de l'écriture typographique du français*, 10e éd. 2020 : 25 € — [Eyrolles](https://www.eyrolles.com/Accueil/Auteur/yves-perrousseaux-197/).
- *Interaction of Color*, édition du 50e anniversaire (prix affiché 21,95 $ par la Neue Galerie, selon le résumé de recherche) — [Neue Galerie](https://shop.neuegalerie.org/products/interaction-of-color-revised-and-expanded-edition).
- *Laws of UX* 2e éd. (livre ; essai gratuit de 30 jours d'O'Reilly Learning signalé) — [lawsofux.com/book](https://lawsofux.com/book).
- Typewolf : lookbooks PDF payants via Gumroad — [Typewolf Gumroad](https://typewolf.gumroad.com).
- Livres Bringhurst, Müller-Brockmann, Lexique IN : vendus en librairie — [Blackwell's, Bringhurst](https://blackwells.co.uk/bookshop/product/The-Elements-of-Typographic-Style-by-Robert-Bringhurst/9780881792126) ; [Portobello, Müller-Brockmann](https://www.theportobellobookshop.com/9783721201451) ; [Open Library, Lexique IN](https://openlibrary.org/isbn/2743304820).
- Cours Domestika, Skillshare, LinkedIn Learning — [Domestika](https://www.domestika.org/en/courses/2429-creative-typesetting-for-editorial-projects) ; [Class Central, Skillshare](https://classcentral.com/course/skillshare-building-a-typographic-grid-and-designing-a-clean-and-modern-layout-82639) ; [Lynda/LinkedIn Learning](https://www.lynda.com/InDesign-tutorials/Using-First-Baseline-options-instead-locking-baseline-grid/5038205/2222131-4.html).

**Stabilité : points d'attention**
- Adobe Help : deux structures d'URL coexistent pour InDesign — [Aligning text](https://helpx.adobe.com/indesign/using/aligning-text.html) ; [Use a baseline grid](https://helpx.adobe.com/indesign/desktop/layout-and-grid-tools/grids/use-a-baseline-grid.html).
- Material : l'URL historique material.io/guidelines et m1/m2 restent en ligne, M3 non vérifié — [material.io guidelines](https://material.io/guidelines/layout/structure.html) ; [m2.material.io](https://m2.material.io/design/layout).
- Atlassian : anciens systèmes typographiques dépréciés (support jusqu'en janvier 2026), pages bêta — [Atlassian Typography](https://atlassian.design/foundations/typography).

### Inferences
- Pour une skill IA, privilégier les URL versionnées (W3C WCAG22, RGAA 4.1.2, GOV.UK Frontend x.y, Carbon v11) et noter la version citée ; éviter les URL Adobe Help profondes sans date de consultation.
- Le meilleur rapport coût/autorité pour l'utilisateur : WCAG + RGAA + Fogra/ECI + Lacroux (gratuits), complétés par l'achat de deux livres (Bringhurst ; Lexique IN ou Perrousseaux) et de *Grid Systems* si budget.

### Gaps
- Prix actuels (novembre 2026) des livres, des abonnements Domestika / Skillshare / LinkedIn Learning et de l'application Albers : non vérifiés.
- Prix et accès du texte normatif ISO 12647-2 : non vérifiés.
- Licences précises (GOV.UK, Carbon, Google Fonts Knowledge) : non vérifiées.

## Question 4 : Quelles bonnes références existent en français ?

### Takeaway
Les références francophones solides sont : le *Lexique des règles typographiques en usage à l'Imprimerie nationale*, Perrousseaux (*Règles de l'écriture typographique du français*), Lacroux (*Orthotypographie*, gratuit), le RGAA (contraste, équivalent français des WCAG), le DSFR et la page Marque de l'État (modèle de design system institutionnel), MDN et web.dev en français pour le contraste, et la bibliographie typographique de l'OQLF. Aucune référence francophone vérifiée ne couvre en détail les grilles modulaires ou la gestion des couleurs print.

### Cited Findings
- *Lexique des règles typographiques en usage à l'Imprimerie nationale* : éditions 1971 → 8e éd. 2017 ; ISBN 978-2-7433-0482-9 pour l'impression 2002 — [Bibliothèques numériques de la Défense](https://bibliotheques-numeriques.defense.gouv.fr/impression/document/ffe40332-22c6-4061-9c6b-0d03a04328ef) ; [Wikiwand / notice](https://extension.wikiwand.com/fr/R%C3%A9f%C3%A9rence:Lexique_des_r%C3%A8gles_typographiques_en_usage_%C3%A0_l%E2%80%99Imprimerie_nationale).
- Perrousseaux, *Règles de l'écriture typographique du français*, 10e éd. 2020, Atelier Perrousseaux — [Eyrolles](https://www.eyrolles.com/Accueil/Auteur/yves-perrousseaux-197/).
- Lacroux, *Orthotypographie*, 2 volumes PDF sous licence CC — [A–F](https://homepages.loria.fr/dmery/cours/typo/orthotypo-A4-A-F.pdf) ; [G–Z](https://homepages.loria.fr/dmery/cours/typo/orthotypo-A4-G-Z.pdf).
- RGAA 4.1.2 et table RGAA/WCAG — [RGAA 4.1.2](https://accessibilite.numerique.gouv.fr/doc/RGAA-v4.1.2.odt) ; [RGAA 4 vs WCAG 2.1](https://design.numerique.gouv.fr/assets/pdf/RGAA4_vs_WCAG2.1.pdf).
- DSFR (licence MIT, circulaire 6411-SG du 7 juillet 2023) et charte typographique de l'État (Marianne, Spectral, Arial en bureautique) — [DSFR CGU](https://www.systeme-de-design.gouv.fr/version-courante/fr/composants) ; [info.gouv.fr, La typographie](https://www.info.gouv.fr/marque-de-letat/la-typographie) ; [info.gouv.fr, Les fondamentaux, la typographie](https://www.info.gouv.fr/charte/charte-graphique-les-fondamentaux/la-typographie).
- MDN en français, « Contraste de la couleur » — [MDN fr](https://developer.mozilla.org/fr/docs/Web/Accessibility/Understanding_WCAG/Perceivable/Contraste_de_la_couleur) ; web.dev en français — [web.dev ?hl=fr](https://web.dev/articles/color-and-contrast-accessibility?hl=fr).
- OQLF, bibliographie sur la typographie — [Vitrine linguistique](https://vitrinelinguistique.oqlf.gouv.qc.ca/24772/la-typographie/bibliographie-sur-la-typographie).
- Supports pédagogiques universitaires en français sur les règles typographiques (exemple : syllabus de l'Université de Liège) — [ORBi ULiège, Règles typographiques (Purnelle)](https://orbi.uliege.be/bitstream/2268/298446/1/R%C3%A8glesTypographiquesSyllabus-Purnelle.pdf) ; [Armand Colin, Quelques règles du code de typographie](https://www.revues.armand-colin.com/sites/default/files/quelques_regles_du_code_de_typographie.pdf).

### Inferences
- Pour un designer au Gabon (pays francophone), le Lexique de l'Imprimerie nationale et Perrousseaux sont les arbitres naturels de l'orthotypographie ; le RGAA fournit une formulation française citable des seuils WCAG, même si le RGAA n'a pas de valeur légale au Gabon.
- Le DSFR est un excellent modèle de méthode (charte + tokens + accessibilité), mais ses éléments de marque (Marianne, DSFR) sont réservés à l'État français : ne jamais les réutiliser pour AFG Bank ou les clients de Cloud Communication.
- Pour les grilles, la couleur et le print, il faudra s'appuyer sur des sources anglophones (Müller-Brockmann, Fogra/ECI, Adobe) ou sur leurs traductions françaises (non vérifiées).

### Gaps
- Traduction française de *Grid Systems in Graphic Design*, de *The Elements of Typographic Style* ou d'*Interaction of Color* : non recherchée / non vérifiée.
- Version française de l'aide Adobe InDesign (helpx.adobe.com/fr/…) : non vérifiée.
- Ressources francophones sur la gestion des couleurs print (guides d'imprimeurs, ECI en français) : non trouvées.
- Disponibilité des cours Domestika en français et autres plateformes francophones : non vérifiée.
- Statut actuel du site orthotypographie.fr : non vérifié.
- Différences précises entre usage typographique québécois (OQLF) et français : non vérifiées.
