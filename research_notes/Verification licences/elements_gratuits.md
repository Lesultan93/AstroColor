# Vérification des licences : éléments gratuits (textures, 3D, polices, mockups, icônes, illustrations)

- **Date de la passe :** 30/11/2026 (heures en UTC, relevées par le script de capture).
- **Rapport vérifié :** `reports/Ressources design et skills IA.md`, section « Photomontage et éléments récupérables » et tableau « Sélection prioritaire par domaine » ; notes `research_notes/Ressources design et skills IA/photomontage_assets.md`.
- **Pages lues :** 39 pages officielles au contenu exploitable, pour 13 ressources (15 hôtes). 4 autres pages ont été chargées sans contenu utile (accueil Fontshare, Pixeden « Tour », liste d'articles d'aide Noun Project, catalogue Poly Haven vide).
- **Pages bloquées ou illisibles :**
  - **velvetyne.fr** : toutes les adresses testées (`/`, `/about/faq/`, `/fonts/`, `/licenses/`, `/fonts/velvelyne/`, `/news/...`) renvoient une redirection 302 vers `/greve/`, une page de grève. Aucune licence n'est lisible.
  - **helpx.adobe.com** : erreur 403 « Access Denied » (Akamai) sur toutes les pages, en navigateur sans interface comme en curl, dont `/fonts/using/font-licensing.html`, `/fonts/using/webfont-licensing.html`, `/fonts/system-subscription-requirements.html` et `/support/fonts.html`.
  - **mockupworld.co/faq/** : redirection 301 vers `www.mockupworld.co`, hôte hors du périmètre réseau. Échec du tunnel.
  - **polyhaven.com/all** : la page s'affiche avec « 0 results », car le catalogue n'est pas chargé. Le nombre de fichiers reste donc invérifiable.
  - **sketchfab.com/3d-models?features=downloadable** : réponse 202 vide, sans contenu. La page d'un modèle n'a pas pu être lue.
  - **Hors périmètre, non tentés :** docs.polyhaven.com (FAQ), www.adobe.com (conditions d'utilisation d'Adobe Fonts), fab.com (boutique Sketchfab actuelle), help.sketchfab.com.
  - **blush.design** : la page a d'abord été bloquée par le contrôle de sécurité de Vercel (429) dans le navigateur sans interface, puis **lue par curl** (200). Les prix ne sont pas présents dans le HTML statique.
- **Hypothèse (non vérifiée) :** AFG Bank Gabon est une grande entreprise dont le chiffre d'affaires ou le financement annuel dépasse **10 M USD**, donc bien au-delà de tout plafond « petite structure ». Le chiffre réel de la banque et de Cloud Communication n'a pas été vérifié.
- **Conventions :** les citations sont en langue originale et recopiées des pages capturées. « Inférence » signale une déduction, jamais une citation. Les fichiers bruts sont dans le dossier temporaire `scratchpad/verif/raw/gratuits/` de la session.

## 1. Tableau de synthèse

| Ressource | Affirmation du rapport | Verdict | Citation officielle courte | URL | Lu le |
|---|---|---|---|---|---|
| Poly Haven | CC0 pour tous les fichiers | **Confirmé** | « Our assets are all licensed as CC0 » ; « You do not need to give credit or attribution » | https://polyhaven.com/license | 30/11/2026 20:28 |
| Poly Haven | « API commerciale sur devis » | **Corrigé** : l'API est gratuite, usage commercial compris ; un crédit visible est demandé pour l'API seulement | « The Poly Haven API is now free for everyone - including commercial use. » | https://polyhaven.com/our-api | 30/11/2026 20:36 |
| Poly Haven | « environ 2 517 » fichiers | **Non vérifiable** (catalogue non chargé) | « 0 results » | https://polyhaven.com/all | 30/11/2026 20:36 |
| ambientCG | CC0 1.0 | **Confirmé** | « All ambientCG assets are provided under the Creative Commons CC0 1.0 Universal License. » | https://docs.ambientcg.com/license/ | 30/11/2026 20:28 |
| Textures.com | Gratuit = licence Indie plafonnée à 150 000 $, donc inadapté à une banque | **Confirmé** | « If you have not made any Premium credit purchase, downloads fall under the Indie license with an annual revenue or funding limit of $150k USD. » | https://www.textures.com/about/terms-of-use | 30/11/2026 20:28 |
| Textures.com | « Premium seulement » ; prix NV | **Corrigé** : seul le palier **Corporate** (> 10 M$, sur devis) convient ; Indie et Studio sont aussi plafonnés. Prix lus. | « Corporate - a commercial use license for entities with more than $10M USD* in funding or annual gross revenue.** » | https://www.textures.com/support/faq-premium-access | 30/11/2026 20:28 |
| Fontshare | ITF EULA, « 100% free for personal and commercial use » ; page non lue ; attribution contradictoire | **Confirmé et précisé** : ITF Free Font License (FFL) v2.0 du 17/08/2026 ; attribution facultative | « You may, but are not required to, identify or credit Indian Type Foundry or Fontshare » | https://www.fontshare.com/licenses/itf-ffl | 30/11/2026 20:28 |
| Fontshare | Interdit la revente et la création d'un service concurrent | **Nuancé** : la licence interdit aussi de transmettre les fichiers aux agences et imprimeurs, de modifier la police (sous-ensemble et conversion compris) et de la proposer dans un service en ligne | « You may not provide the Font Software directly to external designers, agencies, contractors, printers or other service providers. » | https://www.fontshare.com/licenses/itf-ffl | 30/11/2026 20:28 |
| Velvetyne | OFL, MIT, CUTE Conditions ou VFL ; CUTE restrictives pour les grandes entreprises | **Non vérifiable** (site en grève) | « EN GRÈVE » (seul contenu servi) | https://velvetyne.fr/about/faq/ → /greve/ | 30/11/2026 20:28 |
| Adobe Fonts | Inclus dans l'abonnement ; usage commercial | **Confirmé** (page de présentation) | « All the fonts are included with an Adobe subscription » ; « Everything is licensed for personal and commercial use » | https://fonts.adobe.com/about | 30/11/2026 20:30 |
| Adobe Fonts | Print, web, vidéo, logos | **Confirmé** (page de présentation, pas le texte juridique) | « Create images or vector artwork, including logos » ; « Embed fonts in PDFs for viewing and printing » | https://fonts.adobe.com/about | 30/11/2026 20:30 |
| Adobe Fonts | Travaux clients ; fichiers non transmissibles ; imprimeurs ; fin d'abonnement | **Non vérifiable** (FAQ helpx en 403 ; conditions d'utilisation sur un hôte hors périmètre) | — | https://helpx.adobe.com/fonts/using/font-licensing.html | 30/11/2026 20:30 |
| Adobe Fonts | (non mentionné dans le rapport) | **Nuancé** : l'usage dans des logiciels non Adobe relève d'« Adobe Fonts Pro » | « With Adobe Fonts Pro, you can even use fonts in third party software. » | https://fonts.adobe.com/about | 30/11/2026 20:30 |
| Ls.graphics | Commercial, travaux clients compris ; revente et partage des sources interdits | **Confirmé** (conditions du 02/09/2025, rédigées pour les produits achetés) | « You may use Products in your personal and commercial projects, including projects for clients. » | https://www.ls.graphics/terms-of-service | 30/11/2026 20:32 |
| Pixeden | Commercial, travaux clients compris ; revente et partage interdits | **Nuancé** : usage commercial et absence d'attribution confirmés ; les travaux clients ne sont pas mentionnés ; compte d'entreprise réservé aux salariés directs | « All our resources are royalty free for use in both personal and commercial projects. » | https://www.pixeden.com/license | 30/11/2026 20:31 |
| Mockup World | Licence propre à chaque créateur, modifiable sans préavis | **Non vérifiable** (redirection vers un hôte bloqué) | — | https://mockupworld.co/faq/ | 30/11/2026 20:31 |
| unDraw | Commercial sans crédit ; interdit l'IA, les packs et le service concurrent | **Confirmé** | « this license explicitly prohibits the use of unDraw assets, vectors, and images for training, fine-tuning, or developing artificial intelligence » | https://undraw.co/license | 30/11/2026 20:31 |
| Blush | Commercial sans crédit, travaux clients ; revente interdite ; Pro (prix NV) | **Confirmé** ; prix toujours non affiché | « You can use an Illustration to create an End Product for yourself or for a client. » | https://blush.design/license | 30/11/2026 20:36 |
| Open Peeps | CC0 | **Confirmé** | « Free for commercial and personal use under CC0 License. » | https://openpeeps.com/ | 30/11/2026 20:32 |
| Noun Project | Gratuit en CC BY avec crédit ; Pro sans attribution ; prix NV | **Confirmé** ; prix lus | « Free users can insert PNG icons with attribution and must attribute the icon's creator in the end use. » | https://help.thenounproject.com/hc/en-us/articles/115010629968 | 30/11/2026 20:32 |
| Sketchfab | Gratuits en Creative Commons, « surtout BY » ; patrimoine en CC0 ; boutique Standard / Editorial ; migration vers Fab NV | **Nuancé** : licence choisie par chaque auteur ; « surtout BY » non chiffré ; CC0 patrimoine confirmé (2020) ; achats désormais orientés vers Fab | « Users may make User Content available to other users for download for free via either the License Agreement or one of several Creative Commons licenses. » | https://sketchfab.com/terms | 30/11/2026 20:34 |
| Skalgubbar | Visualisation d'architecture seulement ; publicité interdite | **Confirmé** | « Skalgubbar is not to be used as free standing pictures or for product advertisements. » | https://skalgubbar.se/read-me/ | 30/11/2026 20:33 |

## 2. Détail par ressource

### 2.1 Poly Haven
- **Pages lues :**
  - https://polyhaven.com/license (final identique, 200, 20:28:29) : texte de la licence et conditions d'utilisation du site, **texte complet**, sans date de version ;
  - https://polyhaven.com/our-api (200, 20:36:36) : page de présentation de l'API ;
  - https://polyhaven.com/all (200, 20:36:57) : catalogue vide (« 0 results »).
- **Usage commercial et attribution :**
  - « Our assets are all licensed as CC0, which is effectively Public Domain even in jurisdictions that do not support the Public Domain. »
  - « You can use our assets for any purpose, including commercial work. You do not need to give credit or attribution when using them (although it is appreciated). »
- **Redistribution et revente :** « You can redistribute them, share them around, include them when sharing your own work, or even in a product you sell. »
- **Exclusion du CC0 :** la section 4 des conditions du site exclut du CC0 les rendus d'exemple : « All content on this website, excluding the CC0 assets themselves, is protected by intellectual property laws. » La liste qui suit cite « Asset example renders ».
- **Scraping :** il est interdit sans autorisation (« Web scraping or data mining without express permission »).
- **API :**
  - « The Poly Haven API is now free for everyone - including commercial use. »
  - Crédit demandé : « This is a condition of using the live API service, not of the assets themselves: the assets are CC0. »
- **Verdicts :**
  - CC0 : **Confirmé**.
  - « API commerciale sur devis » : **Corrigé**.
  - Nombre de fichiers : **Non vérifiable**.
  - Les interdits cités dans les notes (« se présenter comme l'auteur, relicencier ») venaient de la FAQ docs.polyhaven.com, hors périmètre : **Non vérifiable**.

### 2.2 ambientCG
- **Pages lues :**
  - https://docs.ambientcg.com/license/ (200, 20:28:30) : page de licence complète, sans date ;
  - https://ambientcg.com/ (200, 20:36:36).
- **Citations :**
  - « This applies to the downloadable asset files and the material preview renders shown for each asset on the site. »
  - « You can copy, modify, distribute and perform the assets, even for commercial purposes, all without asking permission. »
  - « You don't need to give credit but I would of course appreciate it »
  - Accueil : « All assets are released under the Creative Commons CC0 license, making them free to use without attribution - even in commercial circumstances. »
- **Catalogue :** la page d'accueil lue n'affiche plus « 2000+ », mais « over 5,000,000 monthly downloads ». La divergence relevée dans le rapport n'a pas pu être retracée.
- **Verdict :** CC0 1.0 **Confirmé**.

### 2.3 Textures.com
- **Pages lues :**
  - https://www.textures.com/about/terms-of-use (200, 20:28:50) : **texte juridique complet**, résumés en bleu « not part of the official legal terms ». Une version PDF « Terms of Service Rev3-22 » est liée mais n'a pas été lue ;
  - https://www.textures.com/support/faq-license (200, 20:28:28) : FAQ ;
  - https://www.textures.com/support/faq-premium-access (200, 20:28:50) : FAQ ;
  - https://www.textures.com/pricing → /pricing/indie (200, 20:29:07) ;
  - https://www.textures.com/pricing/studio (200, 20:29:17).
- **Seuils de chiffre d'affaires :**
  - « If you have not made any Premium credit purchase, downloads fall under the Indie license with an annual revenue or funding limit of $150k USD. »
  - « Indie - a commercial use license for entities with less than $150k USD* annual gross revenue or funding.** » ; « Studio - … between $150k USD* and $10M USD* » ; « Corporate - … more than $10M USD* in funding or annual gross revenue.** »
  - « **Includes parent companies, both by shared trademark or ownership. » ; « Content labelled as "Free" falls under the Indie license tier. »
- **Usage commercial, impression et publicité :**
  - « You are free to use the textures in printed media, such as magazines, CD covers, DVD covers, books, advertisements, packaging design, in-store display materials, and flyers. »
  - « You do not need to mention our website as the source of the materials. »
- **Travaux clients :**
  - « you may sublicense the Content to a third party that uses the Content as part of the works you delivered to such third party »
  - Sites web : « for yourself or directly for a client ».
- **Partage :** « Premium Access is non-transferable, and the use of Premium Access is permitted for a single entity and at one studio or physical location at a certain time. It is prohibited to grant other companies access to your Premium Access account. »
- **Redistribution :** « you are not allowed to resell or give away our photos as 'textures', texture packs, materials, clipart or any other product that competes with our website. »
- **IA :**
  - « Our Content may never be used to train AI, and you may only use AI services that don't train on what you give them. »
  - Conditions : « You may only provide Content to AI-services that do not use it to train or improve their models. »
- **Logos et marques :** « in rare cases a photo may show a logo, brand name or copyrighted design. Be careful with these types of photo »
- **Fin d'abonnement :** « When your Premium Access expires or your account is removed, you can continue to use the images you have downloaded »
- **Prix affichés (pages officielles, facturation mensuelle) :**
  - Indie Starter : 13 $/mois ; Indie Pro : 29 $/mois ;
  - Studio : 119 $/mois ; Studio+ : 199 $/mois ;
  - Corporate : « More than $10M in revenue or funding? CONTACT US ».
- **Verdicts :**
  - Plafond Indie de 150 000 $ : **Confirmé**.
  - « Premium seulement » : **Corrigé** : l'abonnement premium Indie reste plafonné à 150 000 $ et Studio à 10 M$. Sous l'hypothèse posée, la banque relève de **Corporate**.

### 2.4 Fontshare (Indian Type Foundry)
- **Pages lues :**
  - https://www.fontshare.com/ (200, 20:28:29) : accueil quasi vide ;
  - https://www.fontshare.com/licenses/itf-ffl (200, 20:28:50) : **texte juridique complet**, « ITF Free Font License (FFL) Version 2.0 - 17 Aug 2026 ».
- **Usage commercial et médias :**
  - « All Fontshare fonts are 100% free for personal and commercial use. »
  - « You may use the Font Software in any media, including Print, Websites, Mobile or Desktop Applications, Digital Images, Digital Advertising, Social Media, ePublishing, Video, Broadcasting and Games »
- **Logos :** « Logos and wordmarks created using the Font Software may be registered as trademarks. »
- **Attribution :** « You may, but are not required to, identify or credit Indian Type Foundry or Fontshare in works created using the Font Software. »
- **Partage interne :** « Where the Licensee is an organization, the Font Software may be installed, stored, copied and shared internally among its employees »
- **Prestataires (point clé) :**
  - « You may not provide the Font Software directly to external designers, agencies, contractors, printers or other service providers. Any third party wishing to use the Font Software must obtain their own copy directly from Fontshare »
  - « You may provide documents, artwork or other files created using the Font Software to commercial printers »
- **Modification :** « This includes modifying or replacing glyphs, subsetting, format conversion, or altering font names » (interdit sans accord écrit).
- **Service en ligne :** « You may not host, serve, embed or otherwise make the Font Software available for use by third parties through any website, application, online service, SaaS platform, design tool, template editor »
- **PDF :** l'incorporation est permise « provided that the embedded Font Software cannot be extracted or used independently from the document ».
- **Polices « Open Source » :** « governed by SIL Open Font License (OFL) ». Le texte OFL de l'onglet correspondant n'a pas été capturé.
- **IA :** le texte FFL lu ne contient aucune clause sur l'IA (constat d'absence).
- **Verdicts :**
  - Gratuité commerciale : **Confirmé**.
  - Attribution : **Confirmé, facultative** (la contradiction des sources tierces est levée).
  - Restrictions : **Nuancé**, car elles vont au-delà de la revente.

### 2.5 Velvetyne
- **Pages tentées :**
  - https://velvetyne.fr/about/faq/ → https://velvetyne.fr/greve/ (200, 20:28:53) ;
  - https://velvetyne.fr/ → /greve/ (20:29:35) ;
  - en curl (20:30), redirection 302 vers /greve/ pour toutes les autres adresses.
- **Seul contenu servi :** « Velvetyne soutient les lycéen·nes dans leur lutte. […] EN GRÈVE »
- **Verdict :** OFL, MIT, VFL et « CUTE Conditions », y compris la restriction pour les grandes entreprises : **Non vérifiable**. L'exclusion des polices sous CUTE Conditions, proposée dans le tableau « Sélection prioritaire », reste une précaution non sourcée.

### 2.6 Adobe Fonts
- **Pages lues :** pages de présentation, **pas le texte juridique** :
  - https://fonts.adobe.com/ (200, 20:30:28) ;
  - https://fonts.adobe.com/about (200, 20:30:51) ;
  - https://fonts.adobe.com/fonts/source-sans (200, 20:31:28), bloc « Licensing Information ».
- **Pages bloquées :** FAQ de licence et pages d'abonnement sur helpx.adobe.com (403). Les conditions d'utilisation (www.adobe.com/go/adobe-fonts-terms) sont sur un hôte hors périmètre.
- **Inclusion et usage commercial :**
  - « All the fonts are included with an Adobe subscription »
  - « Everything is licensed for personal and commercial use »
  - Page de famille : « The full Adobe Fonts library is cleared for both personal and commercial use. »
- **Usages cités :**
  - « Create images or vector artwork, including logos »
  - « Embed fonts in PDFs for viewing and printing »
  - « Create in-house or commercial video content »
- **Web :** « The full library is licensed for web use with no pageview limits, and Adobe handles the hosting. »
- **Non inclus :**
  - « Self Hosting — Host web font files on your own server » ;
  - « Mobile Apps — Embed fonts in your app UI » ;
  - « Server Use — Install fonts for shared access or automated workflows ».
- **Logiciels tiers :** « Design with Adobe Fonts in all of your Adobe desktop applications. With Adobe Fonts Pro, you can even use fonts in third party software. »
  - **Inférence :** sans Adobe Fonts Pro, l'usage hors applications Adobe (Figma, Affinity, logiciels bureautiques) ne serait pas couvert. À confirmer sur la page d'aide, aujourd'hui bloquée.
- **Verdicts :**
  - Usage commercial, logos, PDF, web et vidéo : **Confirmé** au niveau des pages de présentation.
  - Travaux pour clients, interdiction de transmettre les fichiers, polices chez les imprimeurs, sort des polices et des créations après la fin de l'abonnement : **Non vérifiable**.

### 2.7 Ls.graphics
- **Pages lues :**
  - https://www.ls.graphics/terms-of-service (200, 20:32:01) : **texte juridique complet**, « Last updated: Sep. 2, 2025 » ;
  - https://www.ls.graphics/free-mockups (200, 20:31:42) : résumé ;
  - https://www.ls.graphics/unlimited-access (200, 20:32:27) : offre et FAQ ;
  - https://www.ls.graphics/assets/envelope-mail-mockup (200, 20:32:37) : fiche d'un mockup gratuit, sans mention de licence.
- **Mockups gratuits :** « Free for personal and commercial projects; sign in to download. »
- **Licence (conditions d'utilisation, section 4, ouverte par « By purchasing a Product ») :**
  - « You may use Products in your personal and commercial projects, including projects for clients. »
  - « You may not redistribute, resell, lease, license, sublicense, or otherwise transfer Products to third parties. »
  - « You may not share download links or source files publicly. »
  - « You may not imitate or replicate the core principles of our Products »
- **Marques tierces :** « By accessing and using these assets, you are responsible for ensuring compliance with any applicable third-party brand use guidelines. »
- **Offre Pro :**
  - « One single, full extended license — use freely, just don't resell. »
  - Prix affiché le 30/11/2026, en promotion Black Friday « sale ends December 1 » : « Start from […] $4.50/mo, billed yearly » (prix barré 9 $) ; Pro à 6 $/mois (prix barré 12 $).
- **Attribution et IA :** aucune mention dans les conditions lues (constat d'absence).
- **Inférence :** les mockups gratuits suivent la même section 4. Les conditions ne prévoient pas de licence distincte pour le gratuit, mais le texte vise les produits achetés.
- **Verdict :** **Confirmé**. Le texte complet, jugé « non lu » dans le rapport, est désormais lu.

### 2.8 Pixeden
- **Pages lues :**
  - https://www.pixeden.com/license (200, 20:31:44) : texte de licence complet, sans date ;
  - https://www.pixeden.com/terms (200, 20:32:04) : conditions d'utilisation, sans date ;
  - https://www.pixeden.com/faq (200, 20:32:04) ;
  - https://www.pixeden.com/join (200, 20:37:36) : offres.
- **Usage commercial et attribution :**
  - « All our resources are royalty free for use in both personal and commercial projects. »
  - « We do not ask for you to include any attribution or link back to Pixeden.com »
- **Redistribution :** « You cannot however redistribute, resell, lease, license, sub-license or offer our resources to any third party. »
- **Rendus de l'éditeur en ligne :** « you cannot resell or redistribute the render itself as a mockup, a template or a stock image »
- **Comptes :** « If the membership was created by a company, only its direct employees can use the account on the behalf of the company. »
- **Licence applicable :** la licence publiée sur le site remplace le fichier « license-README-FIRST.txt » des anciens téléchargements.
- **Prix affichés :**
  - Gratuit : 0 $, « Free account have a daily limit of 3 free downloads » ; exports de l'éditeur « watermarked, 2400 px » ;
  - Regular : 9 $/mois (108 $ par an) ou 15 $ sans engagement ;
  - Pro : 18 $/mois (216 $ par an) ou 30 $ ;
  - Enterprise : « Custom licensing & indemnification ».
- **Verdict :** **Nuancé**.
  - Usage commercial, absence d'attribution et interdiction de redistribuer : confirmés.
  - « Travaux clients compris » n'est **pas écrit** dans la licence. **Inférence :** l'usage commercial le couvre probablement.
  - La licence ne contient pas de clause « service concurrent ».

### 2.9 Mockup World
- **Page tentée :** https://mockupworld.co/faq/ (20:31:36 en navigateur, échec du tunnel ; 20:38 en curl, redirection 301 vers https://www.mockupworld.co/faq/, hôte non autorisé).
- **Verdict :** **Non vérifiable**. La recommandation du rapport (vérifier la licence sur la page finale de chaque créateur) reste une précaution, non confirmée par la FAQ.

### 2.10 unDraw
- **Page lue :** https://undraw.co/license (200, 20:31:42), **texte complet** (« Copyright 2026 Katerina Limpitsouni »), précédé d'un résumé.
- **Usage commercial et attribution :**
  - « You can use them for noncommercial and commercial purposes. You do not need to ask permission from or provide credit to the creator or unDraw. »
- **Redistribution et service concurrent :**
  - « This license does not include the right to compile assets, vectors or images from unDraw to replicate a similar or competing service, in any form or distribute the assets in packs or otherwise. »
- **IA :**
  - « this license explicitly prohibits the use of unDraw assets, vectors, and images for training, fine-tuning, or developing artificial intelligence, machine learning models, or similar technologies. »
- **Logos de marques inclus :** « Are provided with the sole purpose to represent the actual brand/service/company that has registered the trademark and must not be used otherwise. »
- **Résumé :** « If you find unDraw or its illustrations to be in the center of what you are doing (e.g. sell or re-distribute one/some of them, train an ai model, add them in an app), then you probably should not proceed. »
- **Verdict :** **Confirmé**.

### 2.11 Blush
- **Pages lues (curl, 200, 20:36:00) :**
  - https://blush.design/license : licence complète, sans date ;
  - https://blush.design/plans : FAQ des offres ;
  - https://blush.design/terms : conditions, « Last updated: 05/11/2020 ».
- **Usage commercial et clients :**
  - « You can use Illustrations for commercial and non-commercial purposes. »
  - « You can use an Illustration to create an End Product for yourself or for a client. »
- **Diffusion :** « You can distribute the End Product through multiple media (i.e. website, social media, eBooks.) »
- **Interdits :**
  - « You can't re-sell, or re-distribute Blush Illustrations. »
  - « You can't use Illustrations as the basis for merchandising. »
  - « You can't compile Illustrations from Blush to replicate a similar or competing service. »
- **Attribution :** « You do not need to ask permission from or provide credit to the illustrator or Blush »
- **Gratuit et payant :** « With the paid plan, you unlock every illustration and gain access to SVG format (vector!). […] The paid plan also offers print-resolution PNGs »
  - **Inférence :** l'offre gratuite peut ne pas fournir la résolution nécessaire à l'impression ou à l'affichage extérieur.
- **Prix :** non présent dans le HTML de la page (chargé dynamiquement) : **NV**.
- **IA :** aucune mention dans la licence lue (constat d'absence).
- **Verdict :** **Confirmé**.

### 2.12 Open Peeps
- **Page lue :** https://openpeeps.com/ (200, 20:32:58), page d'accueil. Il n'y a pas de page de licence séparée.
- **Citations :**
  - « Free for commercial and personal use under CC0 License. »
  - « The library is in the public domain under the CC0 License. This means you can copy, modify, distribute, remix, burn, and use the work, even for commercial purposes, without asking permission. »
- **Verdict :** **Confirmé**.

### 2.13 Noun Project
- **Pages lues :**
  - https://thenounproject.com/legal/ (200, 20:32:58) : **conditions d'utilisation complètes**, « Effective Date: September 2nd, 2026 » ;
  - https://thenounproject.com/pricing/ (200, 20:33:29) ;
  - six articles d'aide (20:32:59 à 20:34:01), mis à jour entre le 26/09/2025 et le 02/09/2026 :
    - « How does icon licensing work? » ;
    - « What licenses do you offer for icons? » ;
    - « How do I give creators credit » ;
    - « If I purchase an icon, can I use it forever? » ;
    - « Can I trademark an icon… » ;
    - « Can I use icons for Commercial Use? ».
- **Licences des icônes :**
  - « Creative Commons Attribution License (CC BY 3.0). This license allows you to use the Icon for free through the Services, as long as you attribute it to the Icon creator. »
  - Il existe aussi des icônes « Public Domain ».
- **Format du crédit :** « The format should be "Icon name" by Creator Name, from Noun Project followed by the license type (CCBY3.0). » Il doit figurer « next to the icon, below the icon, or somewhere on the project ».
- **Offre payante :**
  - « Pro subscribers get unlimited, royalty-free licenses to use icons without attributing the creators. »
  - Après résiliation : « You do not need to maintain your paid subscription to use these icons in your work. »
- **Logos :** « You may not trademark any unmodified icons you have downloaded from the Noun Project. »
- **IA :** « You may not use Content from the Services that is scraped or otherwise collected from the Services for the purposes of training artificial intelligence […] unless you seek The Noun Project's prior approval »
- **Photos (hors périmètre icônes, mais pertinent pour une banque) :**
  - « Sensitive Material » inclut « financial destitution, income loss » ;
  - parmi les « Restricted Activities » : « use in trademarks, trade names, service marks, or logos ».
- **Prix affichés le 30/11/2026, avec le bandeau « Last Chance: 30% Off Pro! » :**
  - Noun Pro : 3,33 $/mois payé à l'année ;
  - Noun Pro Plus : 9,99 $/mois payé à l'année ;
  - Noun Team : 6,67 $/mois (équipe de 2, payé à l'année) ;
  - achat unitaire : « single $4.99 purchase ».
- **Verdict :** **Confirmé**. Les prix, non vérifiés dans le rapport, sont désormais lus.

### 2.14 Sketchfab
- **Pages lues :**
  - https://sketchfab.com/terms (200, 20:34:26) : conditions complètes, « Effective October 27, 2026 », opérateur « KitBash SF Operations LLC » ;
  - https://sketchfab.com/licenses (200, 20:33:00) : **contrat de licence de la boutique** et résumé, sans date ; il indique « Sketchfab is a division of Epic Games, Inc. » ;
  - https://sketchfab.com/features/free-3d-models (200, 20:34:24) ;
  - billet de blog CC0 du 25/02/2020 (200, 20:35:45) ;
  - https://sketchfab.com/store, qui renvoie vers l'accueil (20:34:30).
- **Téléchargements gratuits :**
  - « Users may make User Content available to other users for download for free via either the License Agreement or one of several Creative Commons licenses. »
  - « By downloading User Content made available by other Users, you agree to adhere to the terms of the license that applies at the time of download. »
- **Licence BY :** le blog de 2020 indique « In 2014, Sketchfab adopted Creative Commons Attribution licenses for the newly introduced download option ». Aucune statistique actuelle n'établit que les modèles sont « surtout BY ».
- **CC0 patrimoine :**
  - « cultural organisations using Sketchfab can now dedicate their 3D scans and models to the Public Domain using the Creative Commons Public Domain Dedication (CC0) »
  - lien « EXPLORE ALL 2000+ CC0 MODELS ».
- **Boutique et Fab :**
  - « License thousands of Royalty-Free 3D models on Fab » ;
  - « You can also buy Royalty-Free 3D Models on Fab. »
  - Les conditions propres à Fab (fab.com) n'ont pas été lues.
- **Licence Editorial (contrat de licence §2.3) :** elle interdit tout usage « commercial, promotional, endorsement, advertising or merchandising use ».
- **Licence Standard (§2.2) :**
  - « (f) directly or indirectly promote alcoholic beverages, tobacco, gambling, weapons or explosives » ;
  - « (g) incorporate the Licensed Material into a logo, corporate name, trademark ».
- **Droits des personnes et des marques (§4) :** « Licensor does not grant any right or make any warranty with regard to the use of names, people, trademarks, trade dress, logos »
- **IA (conditions §15) :** les contenus « NoAI » ne peuvent pas servir « (iii) as inputs to Generative AI Programs ».
- **Écart à signaler :** l'opérateur diffère entre les conditions (KitBash SF Operations LLC) et le contrat de licence (Epic Games). **Inférence :** le contrat de licence n'a probablement pas été mis à jour.
- **Verdict :** **Nuancé**.
  - Licence par modèle et CC0 patrimoine : confirmés.
  - « Surtout BY » : non chiffré aujourd'hui.
  - Boutique : désormais orientée vers Fab, dont les conditions n'ont pas été lues.

### 2.15 Skalgubbar
- **Page lue :** https://skalgubbar.se/?p=8 → https://skalgubbar.se/read-me/ (200, 20:33:02), section « How to use Skalgubbar / License ».
- **Citations :**
  - « Skalgubbar is free to use for anyone who wants to bring their visualizations of unbuilt architecture to life. For students as well as for commercial use. »
  - « Skalgubbar is not to be used as free standing pictures or for product advertisements. »
  - « If you intend to use Skalgubbar for anything else than populating visualizations of architecture projects – please do not, since this is not part of the free license. »
- **Verdict :** **Confirmé**.

## 3. Conséquences pour AFG Bank Gabon et Cloud Communication

Cette section s'appuie uniquement sur les citations ci-dessus. Les déductions sont marquées « Inférence ».

- **Poly Haven, ambientCG, Open Peeps : utilisables sans réserve de licence**, pour l'impression, les réseaux sociaux, l'affichage et le web, par la banque comme par l'agence, sans crédit (CC0).
  - Exception chez Poly Haven : les « Asset example renders » du site ne sont pas en CC0. Il faut télécharger le fichier, pas réutiliser l'aperçu.
- **Textures.com : le gratuit est exclu.**
  - Le contenu gratuit relève de la licence Indie, limitée à 150 000 $ de revenus ou de financement, en comptant les « parent companies ».
  - Sous l'hypothèse d'un chiffre supérieur à 10 M$, la banque relève de la licence **Corporate**, sur devis.
  - **Inférence :** si c'est l'agence qui télécharge, le seuil s'apprécie sur l'agence (« entities ») ; elle peut sous-licencier au client le contenu intégré aux œuvres livrées.
  - Un compte premium est réservé à « a single entity and at one studio » : la banque et l'agence ne peuvent pas le partager.
  - Interdit d'entraîner une IA ; seuls les services d'IA qui n'entraînent pas leurs modèles sur ce qu'on leur fournit sont permis.
- **Fontshare : utilisable pour l'impression, la publicité numérique, les réseaux sociaux, le web et un logo déposable, sans crédit.**
  - Ni la banque ni l'agence ne peuvent **se transmettre les fichiers de police**, ni les remettre à un imprimeur : chaque intervenant télécharge sa propre copie sur Fontshare.
  - Il est permis d'envoyer des PDF et des fichiers d'exécution aux imprimeurs.
  - Le sous-ensemble (subsetting) et la conversion de format sont interdits sans accord écrit.
- **Adobe Fonts :**
  - Permis selon les pages de présentation : usage commercial, logos, PDF (lecture et impression), web hébergé par Adobe, vidéo.
  - Non inclus : hébergement sur ses propres serveurs, intégration dans une application mobile, installation sur serveur.
  - **Inférence :** l'usage dans un logiciel non Adobe demande Adobe Fonts Pro.
  - Travaux pour clients, transmission aux imprimeurs et fin d'abonnement : **non vérifiés**. À relire sur helpx.adobe.com avant de fonder la charte typographique de la banque sur Adobe Fonts.
- **Velvetyne et Mockup World : aucune licence lue.** Toute police Velvetyne et tout mockup trouvé via Mockup World restent à vérifier à la source avant usage.
- **Ls.graphics : mockups utilisables pour des projets clients.**
  - Interdit de redistribuer ou de partager les fichiers sources (pas d'envoi du PSD à la banque).
  - La conformité aux chartes des marques tierces visibles dans un mockup incombe à l'utilisateur.
- **Pixeden :**
  - Permis : usage commercial sans crédit.
  - Interdit : redistribuer ou remettre les fichiers à un tiers.
  - Un compte créé par une entreprise ne peut servir qu'à ses « direct employees ». **Inférence :** un graphiste indépendant de l'agence ne devrait pas utiliser ce compte.
  - Les exports gratuits de l'éditeur en ligne portent un filigrane (2 400 px).
- **unDraw : illustrations utilisables sans crédit dans les supports de la banque.**
  - Interdit : les utiliser pour entraîner ou affiner une IA, les redistribuer en packs, les intégrer dans une application centrée sur elles.
  - Les logos de marques présents ne servent qu'à représenter la marque concernée.
- **Blush : utilisable pour la banque ou pour un client, sans crédit.**
  - Interdit : la revente, la redistribution et le merchandising (par exemple une illustration imprimée telle quelle sur un t-shirt promotionnel).
  - SVG et PNG en résolution d'impression sont réservés à l'offre payante. **Inférence :** le gratuit peut être insuffisant pour l'affichage.
- **Noun Project :**
  - En gratuit, le crédit « "Icon name" by Creator Name, from Noun Project (CC BY 3.0) » est obligatoire sur le support.
  - Pour des publicités sans crédit : Noun Pro (3,33 $/mois à l'année, prix promotionnel du 30/11/2026) ou achat à 4,99 $ par icône. La licence reste valable après la fin de l'abonnement.
  - Interdit de déposer comme marque une icône non modifiée (logo de la banque ou d'un produit).
  - Pour les photos de Noun Project, l'usage d'une personne reconnaissable dans un contenu évoquant « financial destitution, income loss » est une activité restreinte.
- **Sketchfab : la licence se vérifie modèle par modèle.**
  - Un modèle « Editorial » est exclu de toute publicité.
  - En licence Standard : pas d'usage dans un logo ; la publicité bancaire n'entre dans aucune des catégories interdites citées (alcool, tabac, jeux d'argent, armes).
  - Les droits des personnes et des marques visibles ne sont jamais garantis.
  - Un modèle marqué « NoAI » ne peut pas servir d'entrée à un outil d'IA générative.
  - Les achats passent désormais par Fab, dont les conditions n'ont pas été lues.
- **Skalgubbar : exclu** de toute publicité de la banque et de tout visuel qui n'est pas une visualisation d'architecture.

### Corrections à reporter dans le rapport
1. Poly Haven : remplacer « API commerciale sur devis » par « API gratuite, usage commercial compris (crédit visible demandé pour l'API seulement) ». Le nombre de 2 517 fichiers est non vérifiable.
2. Textures.com : remplacer « Premium seulement » par « licence Corporate (> 10 M$, sur devis) ; Indie (< 150 000 $) et Studio (< 10 M$) exclus ». Prix lus : Indie de 13 à 29 $/mois, Studio de 119 à 199 $/mois.
3. Fontshare : la licence est l'« ITF Free Font License (FFL) v2.0 du 17/08/2026 » ; l'attribution est facultative ; il est interdit de remettre les fichiers à l'agence ou à l'imprimeur, et de faire du subsetting.
4. Velvetyne : la mention des CUTE Conditions est non vérifiable (site en grève au 30/11/2026).
5. Adobe Fonts : ajouter la mention « Adobe Fonts Pro » pour les logiciels tiers ; le volet « clients, imprimeurs et fin d'abonnement » reste non vérifié.
6. Pixeden : « travaux clients compris » n'est pas écrit dans la licence ; le compte d'entreprise est réservé aux salariés directs.
7. Noun Project et Pixeden : les prix sont désormais lus (voir plus haut).
