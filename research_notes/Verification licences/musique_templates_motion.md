# Vérification des licences : musique, templates vidéo et motion design

- **Date de vérification :** 30/11/2026, entre 20:22 et 20:43 UTC.
- **Rapport vérifié :** `reports/Ressources design et skills IA.md`, sections « Pour une banque, cinq pièges de licence pèsent plus que l'esthétique » et « Motion design : règles chiffrées, licences par projet et Cavalry devenu gratuit », ainsi que `research_notes/Ressources design et skills IA/motion_design.md`.
- **Pages lues :** 51 pages officielles ouvertes avec succès (HTTP 200, texte extrait par navigateur sans interface), dont 8 pages de navigation (accueil, sommaires d'aide). Les réponses de FAQ repliées ont été dépliées avant extraction. Dans les tableaux comparatifs, les coches ont été lues à partir des libellés des icônes (`aria-label="Included"` / `"Not included"` chez Epidemic Sound, icône `V.svg` chez Artlist) : ce sont des lectures du code de la page, pas du texte visible. Les copies texte sont dans `/tmp/claude-0/-home-user-AstroColor/394a4b1c-e3c0-5fce-8681-abb1546dcf79/scratchpad/verif/raw/motion/` ; la copie de la licence Envato est dans `/tmp/claude-0/-home-user-AstroColor/394a4b1c-e3c0-5fce-8681-abb1546dcf79/scratchpad/verif/elements_envato_com_license-terms.txt`.
- **Hypothèse de travail, non vérifiée :** AFG Bank Gabon compte plus de 50 salariés et réalise plus de 10 M$ de chiffre d'affaires annuel. Les effectifs et le chiffre d'affaires de Cloud Communication sont inconnus.
- **Pages bloquées ou illisibles :**
  - `aescripts.com/terms` (et toutes les URL de aescripts.com) : HTTP 403. La page de vérification anti-robot Cloudflare dépend de `challenges.cloudflare.com`, hôte non autorisé. Les pages Animography hébergées sur aescripts sont donc également inaccessibles.
  - `www.epidemicsound.com/policy/v2/legal/` : page vide (400 caractères), parce que son contenu vient de `cdn.contentful.com` et `client-api.epidemicsound.com`, hôtes non autorisés. Le texte juridique intégral d'Epidemic n'a donc pas été lu. `www.epidemicsound.com/licensing/` renvoie 404.
  - `help.lottiefiles.com/.../900002438343-Can-I-use-a-free-animation-...` (URL citée par le rapport) : HTTP 404.
  - Textes des licences Mixkit (fenêtres « View License ») : contenu chargé par un script hébergé sur `assets.mixkit.co`, hôte non autorisé. Seuls l'index des licences et le catalogue ont été lus.
  - Prix de Motion Array : la page `motionarray.com/pricing/` s'ouvre mais n'affiche aucun montant, parce que `assets.motionarray.com` est bloqué.
  - `jitter.video/terms/` : page hébergée sur `jitter.notion.site`, hôte non autorisé.
  - `www.spline.design` et `/pricing` : redirection 307 vers `spline.design`, hôte non autorisé.
  - `cavalry.scenegroup.co` : redirection 301 vers `https://cavalry.studio`, hôte non autorisé (en-tête HTTP observé, contenu non lu).
  - Trois URL devinées sur canva.com pour une annonce de gratuité de Cavalry (`/newsroom/news/cavalry-free/`, `/cavalry-pro-free/`, `/cavalry-now-free/`) : 404.

## 1. Tableau de synthèse

Toutes les pages ont été lues le 30/11/2026 ; l'heure UTC figure dans la colonne « Lu le ».

| Ressource | Affirmation du rapport | Verdict | Citation officielle courte | URL | Lu le |
|---|---|---|---|---|---|
| Envato Elements | Une licence par projet | Confirmé | « If you want to use the same Item for separate projects, you will need to create a new license for each end-use. » | [Licence](https://help.elements.envato.com/hc/en-us/articles/360000628966-Envato-Elements-License) | 20:22 |
| Envato Elements | Projets terminés pendant l'abonnement couverts à vie | Confirmé | « the license is only valid if you complete the End Product while your subscription is active […] the license becomes perpetual » | idem | 20:22 |
| Envato Elements | Transfert au client avec abonnement actif | Confirmé | « you can transfer the final End Product to your client as long as […] your subscription remains active. » | idem | 20:22 |
| Envato Elements | Enregistrer chaque projet | Confirmé | « you must first register the Item for each separate End Product. » | idem | 20:22 |
| Envato Elements | Diffusion TV (non traitée par le rapport) | Nuancé : la musique est exclue de toute diffusion TV ou radio | « Broadcast use is not allowed. » (clauses spéciales « Music Items ») | idem | 20:22 |
| Envato Elements | Taille d'entreprise (Envato absent de la ligne « Taille de l'entreprise ») | Corrigé : abonnement Enterprise obligatoire à partir de 50 salariés | « You need an Enterprise subscription if (i) the organisation you use Envato Elements for has 50 or more employees » | [User Terms](https://help.elements.envato.com/hc/en-us/articles/360000629006-Envato-Elements-User-Terms) | 20:41 |
| Envato Elements | Dès 16,50 $/mois en annuel ; paliers IA depuis le 25/02/2026 | Prix confirmé ; date des paliers non vérifiable | « $16.50 […] /month USD $148.50 for your first year*, billed annually. » (prix promotionnel affiché : 12,38 $) | [Pricing](https://elements.envato.com/pricing) | 20:28 |
| Motion Array | La FAQ exige que le projet soit publié avant la fin de l'abonnement | Confirmé | « To remain licensed, the project must be made publicly available before your subscription ends. » | [License FAQs](https://help.motionarray.com/hc/en-us/articles/37251636136605-License-FAQs) | 20:28 |
| Motion Array | La page licence est plus généreuse (conflit) | Confirmé ; les conditions générales (CGU) du 08/07/2026 ne tranchent pas | « the projects you finished as a paid member will remain covered forever. » | [License](https://motionarray.com/license/) | 20:28 |
| Motion Array | Business ajoute client, publicité payante et broadcast | Corrigé | « broadcast (except broadcasters) […] advertisement (except out of home and billboard advertisements) » ; « subscribers who are companies with over 50 employees require a Business license. » | [Terms of Service](https://motionarray.com/terms-of-service/) ; [Client use](https://help.motionarray.com/hc/en-us/articles/25247349475997-Does-the-license-cover-client-use) | 20:34 |
| Motion Array | 19,99 à 39,99 $/mois (source tierce) | Non vérifiable (aucun montant affiché) | « Business For companies with 50+ employees and agencies » | [Pricing](https://motionarray.com/pricing/) | 20:28 |
| Epidemic Sound | Pro à 16,99 $/mois en annuel | Confirmé | « $16.99 Per month, billed $203.88 yearly. » | [Pricing](https://www.epidemicsound.com/pricing/) | 20:28 |
| Epidemic Sound | Pro couvre le travail client et la publicité digitale | Nuancé : hors TV et cinéma ; entreprises de plus de 10 M$ inéligibles | « (excluding cinema, TV shows, and TV ads) […] companies with a yearly revenue over USD 10 million aren't eligible for the Pro plan. » | [Pro plan](https://www.epidemicsound.com/our-plans/pro-plan/) | 20:30 |
| Epidemic Sound | Business à 30 $/mois en annuel, réservé aux marques de moins de 10 M$ | Confirmé et complété (plafonds agences) | « Brands with annual revenue under $10M » ; « Agencies […] with revenue under $5M, working with clients earning under $50M per year » | [Business plan](https://www.epidemicsound.com/our-plans/business-plan/) | 20:28 |
| Epidemic Sound | Licence perpétuelle sur le contenu publié | Confirmé | « All videos published during an active subscription will be cleared forever. » | [Pro plan](https://www.epidemicsound.com/our-plans/pro-plan/) | 20:30 |
| Epidemic Sound | La TV et l'affichage exigent un palier supérieur ; Enterprise non documenté | Confirmé et précisé | « You can't use the Business plan for out-of-home advertising, livestreams, or radio. » ; ligne « TV broadcasting » cochée seulement pour Enterprise | [Business plan](https://www.epidemicsound.com/our-plans/business-plan/) ; [Pricing](https://www.epidemicsound.com/pricing/?plans=businesses) | 20:30–20:31 |
| Epidemic Sound | Hypothèse : la banque passe par le Pro de l'agence ou par Enterprise | Nuancé | « If your business is larger than USD $25M, if you're a public entity […] the Enterprise plan is for you. » | [Pricing](https://www.epidemicsound.com/pricing/) | 20:30 |
| Artlist | L'affichage extérieur exige le palier Business | Confirmé (nom exact : Max Business, ou Enterprise) | « Under the Max Business plan, the following uses are also covered: […] Out-of-home and billboard advertisements » | [Artlist License](https://artlist.io/help-center/privacy-terms/artlist-license) | 20:32 |
| Artlist | Max Business au-delà de 50 salariés | Confirmé (obligatoire) | « you must have a Max Business plan to be covered by this License (or a customized Enterprise license). » | idem | 20:32 |
| Artlist | Prix non vérifiés | Corrigé : prix désormais lus | « Max Business $ 399 /month Billed annually » | [Pricing](https://artlist.io/page/pricing) | 20:33 |
| LottieFiles | Lottie Simple License commerciale | Confirmé | « reproduce, modify, publish, distribute […] such Files, including for commercial purposes » | [Lottie Simple License](https://lottiefiles.com/page/license) | 20:35 |
| LottieFiles | Attribution encouragée, non obligatoire (un guide tiers dit le contraire) | Confirmé ; le guide tiers est contredit | « Use of Files without attributing the creator(s) of the Files is permitted under this license, though attribution is strongly encouraged. » | idem | 20:35 |
| LottieFiles | Services non commerciaux en Free ou Individual ; Team à 24,99 $ | Confirmé | « The Individual Plan and Free Plan are strictly for non-commercial use only. » ; « $24.99 Per user / month, Billed annually. » | [Terms](https://lottiefiles.com/page/terms-and-conditions) ; [Pricing](https://lottiefiles.com/pricing) | 20:35 |
| Rive | Tous les fichiers du Marketplace sous CC BY | Confirmé (CC BY 4.0) | « Marketplace files are all shared under a CC BY license. » | [Marketplace](https://rive.app/docs/community/marketplace-overview) | 20:34 |
| Rive | Cadet à 9 $/mois | Confirmé en annuel (108 $/siège/an) ; 17 $ en mensuel | « Cadet $17/seat/mo $108/seat/year » | [Pricing doc](https://rive.app/docs/account-admin/pricing) | 20:34 |
| Rive | Aucun seuil signalé dans le rapport | Corrigé : Enterprise obligatoire au-delà de 10 M$ de CA | « annual gross revenues exceeding USD $10 million, you may only use the Services under our Enterprise plan. » | [Terms of Service](https://rive.app/docs/legal/terms-of-service) | 20:35 |
| Mister Horse | Version gratuite utilisable commercialement | Confirmé | « Yes you can use the free version in the same scope as the paid versions. » | [Pricing](https://misterhorse.com/pricing) | 20:35 |
| Mister Horse | EULA mono-utilisateur, deux ordinateurs ; broadcast non lu | Confirmé ; broadcast désormais lu et autorisé | « can broadcast it or make it available online to an unlimited number of viewers. » | [Terms of Use (EULA)](https://misterhorse.com/terms-of-use) | 20:36 |
| Mister Horse | 198 $/an ; gratuit avec plus de 1 000 éléments | Confirmé | « Annual plan $16.50/mo […] $198 » ; « Over 1,000 assets » | [Pricing](https://misterhorse.com/pricing) | 20:35 |
| aescripts + aeplugins | Licence produit par produit ; remboursement sous 90 jours ; CGU du 14/10/2025 | Non vérifiable (403, Cloudflare) | — | [Terms](https://aescripts.com/terms) | 20:35 |
| Animography | Usage commercial ; redistribution interdite | Non vérifiable (hébergé sur aescripts) | — | aescripts.com | 20:35 |
| Mixkit | Licence gratuite commerciale pour les templates vidéo | Confirmé (page catalogue) ; texte de la licence illisible | « Each template is customizable and easy to use across both commercial and personal projects. » | [Free video templates](https://mixkit.co/free-video-templates/) | 20:35 |
| Mixkit | Certains éléments « Restricted » | Nuancé : la licence Restricted concerne la catégorie Stock Video | « Stock Video Restricted License » (index) ; une seule licence (Free) listée pour les Video Templates | [License](https://mixkit.co/license/) | 20:35 |
| Freesound | Licences CC0, CC BY et CC BY-NC selon le son | Confirmé, plus l'ancienne Sampling+ | « freesound lets the user select one of three licenses for their sounds. And, we used to have a 4th license » | [FAQ](https://freesound.org/help/faq/) | 20:35 |
| Freesound | BY-NC exclut la publicité | Nuancé | « "Noncommercial" works like attribution, but you can't earn any money with the piece of work you create! » | idem | 20:35 |
| Jitter | Gratuit avec filigrane, en 720p | Confirmé | « 720p, 30fps export » ; « upgrade to the Pro or Max plans to remove the watermark » | [Pricing](https://jitter.video/pricing/) | 20:38 |
| Jitter | Pro avec licence commerciale | Non vérifiable (CGU bloquées ; rien sur la page des prix) | — | [Pricing](https://jitter.video/pricing/) | 20:38 |
| Jitter | Pro entre 12 et 15 $/mois | Corrigé : 15 $ en annuel, 19 $ en mensuel | « $15 per editor / month billed annually » ; « $19 per editor / month billed monthly » | idem | 20:38 / 20:42 |
| Spline | Prix ; licence des fichiers communautaires | Non vérifiable (redirection vers un hôte bloqué) | — | [Pricing](https://www.spline.design/pricing) | 20:38 |
| Cavalry | Rachat par Canva (confirmé le 24/02/2026) | Rachat confirmé ; date non vérifiable (aucune date affichée) | « Canva has acquired Cavalry and MangoAI » | [Canva Newsroom](https://www.canva.com/newsroom/news/mangoai-cavalry-acquisition/) | 20:38 |
| Cavalry | Pro gratuit pour les artistes individuels, usage commercial compris, depuis le 16/04/2026 | Non vérifiable ; l'article Canva cité par le rapport ne le dit pas | « Everything that is free in Cavalry today will remain free. » | [Canva Newsroom](https://www.canva.com/newsroom/news/cavalry/) | 20:38 |

## 2. Détail par ressource

### 2.1 Envato Elements

**Pages lues**
| Page | URL demandée → URL finale | Lu le (UTC) | Nature | Version |
|---|---|---|---|---|
| Envato Elements License | elements.envato.com/license-terms → help.elements.envato.com/hc/en-us/articles/360000628966-Envato-Elements-License | 20:22:48 (relu à 20:28) | Texte juridique intégral | « Last revised: October 6, 2026 » ; page mise à jour le 23/11/2026 |
| Envato Elements User Terms | help.elements.envato.com/hc/en-us/articles/360000629006-Envato-Elements-User-Terms | 20:41:34 | Texte juridique intégral | « Last revised: November 10, 2026 » |
| Envato Elements License FAQ | …/articles/360000629346-Envato-Elements-License-FAQ | 20:41:34 | FAQ officielle | mise à jour le 23/11/2026 |
| Correct Usage of Envato Elements Items | …/articles/360000621783 → …-Correct-Usage-of-Envato-Elements-Items | 20:28:34 | Résumé (« does not replace or supersede the full licence terms ») | — |
| Pricing | elements.envato.com/pricing | 20:28:33 | Page de prix | offre « Cyber » en cours |
| Enterprise | elements.envato.com/pricing/enterprise | 20:41:34 | Page commerciale | — |

**Citations**
- Usage commercial et licence par projet : « When you download an Item, a license is created. This license grants you a non-exclusive, commercial, worldwide and revocable right to use the Item for: a. Use for a Specific Project » (licence, clause « License granted »).
- Abonnement actif : « To license and use an Item, you must have a valid and active subscription for Envato Elements. If you want to use the same Item for separate projects, you will need to create a new license for each end-use. »
- Fin d'abonnement : « the license is only valid if you complete the End Product while your subscription is active. Once the Item has been incorporated into a completed End Product during an active subscription term, the license becomes perpetual » ; « If you cancel your subscription and have not completed your End Product, the license for the Item is terminated ». FAQ : « You cannot use an Item in a new project to create a new End Product after this, even if you have downloaded the Item prior to the cancellation. »
- Enregistrement : « if you wish to use different assets from the Item to make different End Products, you must first register the Item for each separate End Product. » Résumé en tête de licence : « any existing uses that you registered are still covered. » FAQ : « you can download the license under “My Downloads’ in your account and pass the license to the client ».
- Déclinaisons : « a 30-second cut of a 2-minute video (the End Product) for the same client who wants a shorter video for the same campaign is not a new End Product and does not require an additional license. » (FAQ)
- Travail client : « you can transfer the final End Product to your client as long as you have followed the requirements in sections 5 and 6 and your subscription remains active. » Résumé « Correct Usage » : « Active subscription at time of transfer — you must have an active Envato Elements subscription at the point you transfer the end product to your client. »
- Fichiers sources livrés au client : « Handing over raw source files that contain the original downloaded item as a separable layer or asset may violate this condition. » (résumé « Correct Usage »)
- Diffusion, cas général : « Each license for an Item includes the right to utilize the Item through communication to the public (performance), broadcast, display, distribution, and reproduction, but only as a part of the End Product ».
- Diffusion, musique : « Broadcast use is not allowed. For these purposes, a broadcast includes: i. traditional television or radio broadcasts (e.g. terrestrial, cable or satellite TV and broadcast radio) ». FAQ : « Streaming TV and video-on-demand (e.g. YouTube Live or video available on a streaming platform such as Netflix) are considered broadcast use. » Effets sonores : « your Envato Elements subscription does allow you to use sound effects for Broadcast use. »
- Taille d'entreprise : « Elements for Individuals is a single seat usage subscription only, available for use by a single real person or for a single seat usage by a company with less than fifty employees. » ; « You need an Enterprise subscription if (i) the organisation you use Envato Elements for has 50 or more employees; (ii) you need more than 5 seats on one account » (User Terms). La licence lue s'applique « to Individuals and Teams subscriptions for Envato Elements only ».
- Redistribution et templates : « You can't redistribute an Item as stock, in a tool or template, or with source files. »
- Personnes représentées : « If an Item contains an image of a person, even if the Item has a model release, you can't use it in a way that creates a fake identity, implies personal endorsement of a product by the person, or in connection with sensitive subjects. »
- Attribution : « No, it is not mandatory to give the author credit. » (FAQ)
- IA : « Content generated using Envato's AI tools […] is governed by the Envato AI Product Terms » (résumé « Correct Usage ») ; « AI Music assets also come with a commercial license, but it comes with additional limitations » (page des prix). Les AI Product Terms n'ont pas été lues.
- Prix : Core « $16.50 $12.38 /month USD $148.50 for your first year*, billed annually » ; Plus « $39 $33.15 /month » ; Ultimate « $168 $142.80 /month » ; « Price in US Dollars, excludes local tax. » Enterprise : « Perfect for organizations, agencies, and companies with more than 50 employees ».

**Verdicts**
- Licence par projet, couverture à vie des projets terminés, transfert avec abonnement actif, enregistrement : **Confirmé**.
- Broadcast : **Nuancé**. Le produit fini peut être diffusé, mais la musique Envato est exclue de la TV, de la radio et du streaming TV ou VOD ; les effets sonores ne le sont pas.
- Seuil de taille : **Corrigé**. Le rapport ne cite pas Envato parmi les seuils ; or les User Terms imposent Enterprise à partir de 50 salariés.
- Prix : 16,50 $/mois en annuel **Confirmé** (Core). La date du 25/02/2026 pour les paliers IA est **non vérifiable** : la page des prix montre les paliers Core, Plus et Ultimate avec crédits IA, sans date.

### 2.2 Motion Array

**Pages lues**
| Page | URL | Lu le (UTC) | Nature | Version |
|---|---|---|---|---|
| License FAQs | help.motionarray.com/…/37251636136605-License-FAQs | 20:28:33 | FAQ officielle | « Updated June 30, 2026 » |
| License | motionarray.com/license/ | 20:28:33 | Page de synthèse | non datée |
| Terms of Service | motionarray.com/terms-of-service/ | 20:34:00 | Texte juridique intégral | « As of July 8, 2026 » |
| Does the license cover client use? | …/25247349475997-… | 20:34:00 | Aide | « Updated February 18, 2025 » |
| How Does The License Work? | …/9442171935005-… | 20:34:01 | Aide | « Updated September 02, 2024 » |
| Can I Use Motion Array Assets For Commercial Use? | …/8995487565981-… | 20:34:00 | Aide | « Updated June 30, 2026 » |
| Motion Array Plans | …/22284184989341-Motion-Array-Plans | 20:28:33 | Aide | « Updated May 18, 2025 » |
| Pricing ; Business | motionarray.com/pricing/ ; /business/ | 20:28 ; 20:32 | Pages commerciales | aucun montant affiché |

**Citations**
- Fin d'abonnement, version stricte (FAQ du 30/06/2026) : « once your subscription has been cancelled or downgraded, you cannot use those assets in new or unpublished projects. » ; « To remain licensed, the project must be made publicly available before your subscription ends. » ; « If a video is uploaded as Private or Unlisted during your subscription and is only made Public after your subscription has ended, it is not considered published ».
- Fin d'abonnement, version souple (page licence, non datée) : « If you ever have to cancel for any reason, the projects you finished as a paid member will remain covered forever. »
- Fin d'abonnement, article de 2024 : « if you were editing a commercial using Motion Array products, you would need an active subscription, but you could continue to air the commercial for as long as you like without an active subscription. »
- CGU : la recherche de « publish », « finished », « perpetual » et « forever » ne renvoie aucune clause sur l'après-abonnement ; seule clause trouvée : « Access to previously downloaded files at MotionArray.com will be revoked upon downgrading your account to a free plan. »
- Diffusion et publicité (CGU, 2.c) : « may be incorporated into a derivative work such as a film feature, video, broadcast (except broadcasters), multimedia, advertisement (except out of home and billboard advertisements) ».
- Licence Business (CGU, section 4) : « a. A company, foundation or other legal entity with more than 50 employees or which is part of a business group with over 50 employees » ; « d. Broadcasters » ; « f. Out of home and billboard advertisements ».
- Travail client : « On any of our plans, you can use Motion Array assets in a derivative work to distribute to clients » ; « For freelancers, the size of your client's company does not affect your licensing. However, subscribers who are companies with over 50 employees require a Business license. »
- Agences (article « Plans », mai 2025) : « Business plans are for teams in companies with over 50 employees and creative agencies of any size. » Page des prix : « Business For companies with 50+ employees and agencies ».
- Usage commercial (juin 2026) : « Broadcast, film, internet, radio, and other distribution channels - these are all covered with our license, and there is no need to credit anyone in final projects. »
- Templates : il est interdit de distribuer les fichiers « as templates, stand-alone backgrounds, stock elements » (CGU 3.a) ; « You can not provide a service to complete a template for a third party on Fiverr or Youtube or another customization platform. » (aide)
- IA : il est interdit d'utiliser les produits « for purposes of machine learning and/or Artificial Intelligence (“AI”) training » (CGU 3.m).

**Verdicts**
- Conflit entre la FAQ (publier avant la fin) et la page licence (projet terminé couvert à vie) : **Confirmé**. Les CGU du 08/07/2026 ne tranchent pas. Seul le texte le plus récent et le plus précis, la FAQ du 30/06/2026, exige une publication publique avant la fin de l'abonnement.
- « Business : client, publicité payante, broadcast » : **Corrigé**. Selon les CGU, une licence payante standard couvre déjà le travail client, la publicité et la diffusion d'une œuvre dérivée. La licence Business est exigée pour les entités de plus de 50 salariés (groupe compris), les diffuseurs (broadcasters), l'affichage extérieur et les plus de 20 utilisateurs.
- Prix de 19,99 à 39,99 $ : **Non vérifiable**.

### 2.3 Epidemic Sound

**Pages lues**
| Page | URL | Lu le (UTC) | Nature |
|---|---|---|---|
| Pricing & Licensing (onglets Individuals et Businesses, FAQ dépliée, tableau comparatif) | www.epidemicsound.com/pricing/ | 20:28–20:31 | Page commerciale avec FAQ ; non datée |
| Pro plan (FAQ dépliée) | /our-plans/pro-plan/ | 20:28–20:30 | Page de plan |
| Business plan (FAQ dépliée) | /our-plans/business-plan/ | 20:28–20:30 | Page de plan |
| Enterprise ; How it works | /enterprise/ ; /how-it-works/ | 20:32 | Pages commerciales |
| Legal (texte juridique intégral) | /policy/v2/legal/ | 20:31 | **Bloquée** (contenu chargé depuis des hôtes non autorisés) |

**Citations**
- Prix : Creator « $9.99 Per month, billed $119.88 yearly » ; Pro « $16.99 Per month, billed $203.88 yearly » ; Pro Plus « $39.99 Per month, billed $479.88 yearly » ; Business « $30 Per month, billed $360 yearly » ; Business Plus « From $100 Per month, billed from $1,200 yearly » ; Enterprise « Custom ».
- Pro, contenu : « Licensing for digital ads » ; « Licensing for client work ». FAQ : « you have full sublicensing rights, which means you’re covered to produce content for your clients to publish on their channels. »
- Pro, éligibilité : « The Pro plan is for freelancers and businesses soundtracking commercial productions (excluding cinema, TV shows, and TV ads). Publishers with a yearly revenue over USD 5 million and companies with a yearly revenue over USD 10 million aren't eligible for the Pro plan. »
- Pro, publicité : « Yes, as long as it's an online campaign and you’re not a major corporation or publisher, or government entity. »
- Business, éligibilité : « Brands with annual revenue under $10M » ; « Agencies, publishers, and production companies with revenue under $5M, working with clients earning under $50M per year ». FAQ : « Public institutions, major publishers making over $5 million per year, and companies making more than $10 million per year are not eligible for the Business plan. »
- Business, limites : « You can't use the Business plan for out-of-home advertising, livestreams, or radio. »
- Seuils : « Business Plus […] For growing teams producing content at scale with a business revenue up to $25m. » ; Enterprise « For brands and agencies with complex workflows, global distribution and a business revenue over $25m. » ; « If your business is larger than USD $25M, if you're a public entity, or you have advanced or custom soundtracking needs, the Enterprise plan is for you. »
- TV : tableau « Businesses », ligne « TV broadcasting — Use our tracks in TV shows and ads » : Business « Not included », Business Plus « Not included », Enterprise « Included » (libellés des icônes). La ligne « Radio » suit le même schéma. Dans l'onglet « Individuals », Creator, Pro et Pro Plus sont tous « Not included » pour la TV.
- Contradiction : la page Business plan dit de Business Plus « Extended rights for local broadcast and live events, so the music you use on social also works on TV and on stage », alors que le tableau ne coche pas la TV pour Business Plus.
- Enterprise : « your license can be customized to cover all your publishing needs — from any online platform or broadcast format, to offline events and the metaverse. » ; « Enterprise agreements have a minimum term of 12 months. »
- Fin d'abonnement : « All videos published during an active subscription will be cleared forever. Any videos published after the subscription period has ended will not be cleared. » (Pro) ; « What happens to our published content if we cancel our Enterprise plan? The content you publish during an active subscription will remain cleared forever. »
- Affichage extérieur : interdit en Business (citation ci-dessus) ; aucune page lue ne cite nommément l'affichage extérieur comme couvert par Enterprise.

**Verdicts**
- Prix de Pro et de Business, licence perpétuelle sur le publié : **Confirmé**.
- « Pro couvre client et publicité digitale » : **Nuancé**. C'est exact pour le web, mais le plan exclut la TV et le cinéma, et une entreprise de plus de 10 M$ n'y est pas éligible.
- « Business réservé aux marques de moins de 10 M$ » : **Confirmé et complété**. Les agences doivent réaliser moins de 5 M$ et travailler pour des clients de moins de 50 M$.
- « Enterprise non documenté » : **Corrigé**. Enterprise vise les plus de 25 M$ et les entités publiques, avec un contrat d'au moins 12 mois ; aucun prix n'est publié.
- Texte juridique intégral : **non lu** (page bloquée).

### 2.4 Artlist

**Pages lues**
| Page | URL | Lu le (UTC) | Nature | Version |
|---|---|---|---|---|
| Artlist License | artlist.io/help-center/privacy-terms/artlist-license | 20:32:50 | Texte de licence intégral (Pro / Business) | « Effective February 15, 2026 » |
| Comparing Artlist's Stock plans | help.artlist.io/…/29648130316829-Comparing-Artlist-s-Stock-plans | 20:32:51 et 20:33:22 | Aide (tableau) | non datée |
| Pricing (onglets AI Suite et Stock Catalog) | artlist.io/page/pricing → /page/pricing/max | 20:32:49 et 20:33:27 | Page de prix | offre « Holiday Sale » sur les plans IA annuels |

**Citations**
- Paliers : « Artlist has two types of license - Social and Pro / Business. »
- Affichage extérieur : « Under the Max Business plan, the following uses are also covered: Audiobooks, DVDs, Blu-ray / Out-of-home and billboard advertisements ». Tableau d'aide : ligne « Out-of-home campaigns » cochée seulement pour Max Business et Enterprise.
- Taille d'entreprise (section 11) : « if you work for an agency, broadcaster or for a company (or any other legal entity) that has more than 50 employees, you must have a Max Business plan to be covered by this License (or a customized Enterprise license). This also applies if your company is part of a group of companies that has more than 50 employees in total. » Tableau d'aide : « Artlist Max Business provides a licenses for all creative agencies, broadcasters and businesses with over 50 employees. »
- Diffuseurs : « If you operate as a broadcaster, you are required to hold a Max Business plan or an Enterprise Agreement ». La diffusion d'un projet est permise ; mais « if you or your client reproduces a Project, or uses a Project for broadcast or other public performance, you may receive requests for payment of mechanical reproduction and/or public performance royalties » (section 9).
- Travail client : « If you’re hired to create the Project, your client is covered by your license and can use the Project. » ; « only you can download the Assets and use them to create a Project. »
- Fin d'abonnement : « You're covered to create and publish your Projects while your account is active. When your subscription expires, those Projects can remain published in any media, but any new projects will not be covered. »
- Sujets sensibles : « you can't intentionally portray the Asset or model where applicable in a negative way and must indicate that the model has no connection to the Project's content (for example: stating the following: “Stock footage, posed by model”). »
- Redistribution : « You can't resell and/or upload the Asset or any Projects to stock platforms. »
- IA : les assets ne peuvent pas être « included in datasets for machine learning, AI training » ; « Assets may not be used with AI services that claim ownership or rights in the generated output ».
- Prix (onglet Stock Catalog) : « Music & SFX Starting at $ 9 99 /month » (période de facturation non lue) ; « Max […] $ 50 66 /month Billed annually 16,500 credits » ; « Max Business $ 399 /month Billed annually […] Includes 7 team members ».

**Verdicts** : l'affichage extérieur exige Max Business ou Enterprise, et Max Business est obligatoire au-delà de 50 salariés (**Confirmé**). Les prix, que le rapport marquait comme non vérifiés, sont désormais lus (**Corrigé**). La formule « agency, broadcaster or […] company […] that has more than 50 employees » est ambiguë : on ne sait pas si toute agence ou seulement une agence de plus de 50 salariés doit prendre Max Business. Le tableau d'aide dit « all creative agencies ». **Inférence :** Cloud Communication pourrait relever de Max Business quel que soit son effectif ; à faire confirmer par écrit par Artlist.

### 2.5 LottieFiles

**Pages lues**
| Page | URL | Lu le (UTC) | Nature | Version |
|---|---|---|---|---|
| Lottie Simple License | lottiefiles.com/page/license | 20:35:07 | Texte intégral | « (FL 9.13.21) » |
| Crediting Animation Creators | help.lottiefiles.com/…/900002475966-… | 20:34:52 | Aide | 29/10/2026 |
| Commercial Use of LottieFiles Services | help.lottiefiles.com/commercial-use-guide | 20:34:51 | Aide | 10/11/2026 |
| Terms and Conditions | lottiefiles.com/page/terms-and-conditions | 20:35:08 | Texte juridique intégral | « Last Modified: 10th November 2026 » |
| Pricing | lottiefiles.com/pricing | 20:34:51 | Page de prix | — |
| Article cité par le rapport | help.lottiefiles.com/…/900002438343-… | 20:34:52 | **404** | — |

**Citations**
- Usage commercial : « Permission is hereby granted, free of charge, […] to download, reproduce, modify, publish, distribute, publicly display, and publicly digitally perform such Files, including for commercial purposes ».
- Clause de reprise à l'identique (share-alike) : « provided that any display, publication, performance, or distribution of Files must contain (and be subject to) the same terms and conditions of this license. »
- Attribution : « Use of Files without attributing the creator(s) of the Files is permitted under this license, though attribution is strongly encouraged. » ; « No. You don’t have to credit the creator when you use free or premium animations from LottieFiles. »
- Services LottieFiles : « Starter ❌ Not allowed », « Individual ❌ Not allowed », « Team ✅ Allowed », « Enterprise ✅ Allowed » ; « Free public animations are covered by the Lottie Simple License and can be used commercially. » ; CGU : « The Individual Plan and Free Plan are strictly for non-commercial use only. » ; la définition du commercial inclut « Broadcast and Streaming » et « Client Projects ».
- Enterprise : « designed for organizations that are creating, collaborating on, and implementing animations for commercial purposes and have more than ten (10) users per workspace. »
- IA : « This doesn’t apply to animations made with Lottie AI, which can be used commercially on every plan under our Lottie AI Terms. »
- Prix : « Team For teams working on commercial projects $24.99 Per user / month, Billed annually. »

**Verdicts** : licence commerciale, attribution non obligatoire, services non commerciaux en Starter et Individual, Team à 24,99 $ : **Confirmé**. Le guide tiers qui exige l'attribution est contredit par le texte de la licence. L'URL d'aide citée par le rapport est périmée (404).

### 2.6 Rive

**Pages lues** : Marketplace Overview (rive.app/docs/community/marketplace-overview, 20:34:51, documentation) ; Pricing doc (rive.app/docs/account-admin/pricing, 20:34:51) ; Pricing (rive.app/pricing, 20:34:50) ; Terms of Service (rive.app/docs/legal/terms-of-service, 20:35:39, texte intégral, « Last Updated: May 20, 2026 »).

**Citations**
- Licence des fichiers communautaires : « Marketplace files are all shared under a CC BY license. » CGU, « Community Content » : « may be remixed, modified and used by all Users […] under the creative commons license described at https://creativecommons.org/licenses/by/4.0/. »
- Seuil de chiffre d'affaires (CGU, section « 6. Enterprise Accounts ») : « If you (or your organization, including any parent or affiliate entities) have annual gross revenues exceeding USD $10 million, you may only use the Services under our Enterprise plan. »
- Prix : « Cadet $17/seat/mo $108/seat/year […] (3 seats max) » ; « Voyager $49/seat/mo $384/seat/year […] (25 seats max) » ; « Enterprise — $1,440/seat/year Large organizations ($10M+ annual revenue) » ; page des prix : Cadet « $9 /seat/mo », Enterprise « $120 /seat/mo ».
- Version gratuite : « Free exports play a Rive splash screen. Upgrade to remove it. »
- Moteurs d'exécution : « The Rive runtimes are open source under the MIT license. »
- IA : il est interdit d'utiliser « the AI Features or any Output to develop, train, or improve any artificial intelligence or machine learning models ».

**Verdicts** : Marketplace sous CC BY **Confirmé** (version 4.0). Aucune page Rive lue ne mentionne l'usage commercial ; **Inférence :** la CC BY 4.0 l'autorise avec attribution, mais le texte de la licence n'a pas été ouvert (creativecommons.org n'est pas autorisé). Cadet à 9 $ **Confirmé** en équivalent annuel. Plafonds de sièges : 3 pour Cadet et 25 pour Voyager selon les pages officielles, ce qui tranche le conflit relevé par le rapport. Le seuil de 10 M$ qui impose Enterprise est absent du rapport (**Corrigé**).

### 2.7 Mister Horse : Animation Composer

**Pages lues** : Pricing avec FAQ (misterhorse.com/pricing, 20:35:54) ; Terms of Use, qui est l'EULA désignée comme « End User License Agreement » sur la page des prix (misterhorse.com/terms-of-use, 20:36:09, texte intégral, « Last updated June 16, 2023 ») ; General Terms and Conditions (20:36:09, non exploitées).

**Citations**
- Version gratuite : « Yes you can use the free version in the same scope as the paid versions. You can create an unlimited number of on-demand videos in closed format, even for commercial purposes. »
- Diffusion (EULA 2.2) : « The Licensee can distribute a Work through multiple media, can broadcast it or make it available online to an unlimited number of viewers. »
- Clients (EULA 2.3) : « The Licensee can create Works for himself or for his Clients. If a Work is created for a Client, then the License is sub-licensed to the Client only for use in that specific Work. »
- Utilisateur et postes : « This is a single user license for the Licensee. » (4.3) ; « may activate the Package on up to 2 devices » (3.2).
- Templates (4.5 a) : interdiction de redistribuer « as stock, in a tool or template, with source files, or as a sound effect ».
- Fin d'abonnement : « When the subscription is cancelled, you still have the rights to the content you've produced using the plugins. »
- Prix : « Annual plan $16.50/mo […] $198 » (offre Black Friday : 148 $ la première année) ; « Monthly plan $19.90/mo » ; plan gratuit : « Over 1,000 assets ».

**Verdicts** : tout est **Confirmé**. Les clauses broadcast, jusque-là non lues, autorisent la diffusion. L'EULA ne contient aucune clause sur la taille de l'entreprise ni sur l'IA.

### 2.8 aescripts + aeplugins (et Animography)

**Non vérifiable.** `https://aescripts.com/terms` et toutes les URL testées (`/`, `/eula`, `/license-agreement`) renvoient HTTP 403 avec une page Cloudflare « Performing security verification » (20:35:54 UTC). La vérification exige `challenges.cloudflare.com`, hôte non autorisé. Aucune clause n'a été lue : ni licence produit par produit, ni remboursement sous 90 jours, ni CGU du 14/10/2025, ni conditions Animography.

### 2.9 Mixkit

**Pages lues** : Free Video Templates (mixkit.co/free-video-templates/, 20:35:53, catalogue avec FAQ) ; License, index des licences (mixkit.co/license/, 20:35:53) ; Terms (mixkit.co/terms/, 20:35:53, « Last revised: October 2, 2025 ») ; une fiche de template (mixkit.co/free-after-effects-templates/tagline-bold-text-546/, 20:37:44). Les textes des licences ne s'affichent pas (script bloqué).

**Citations**
- « Each template is customizable and easy to use across both commercial and personal projects. »
- « No sign up, no attribution required - just simply download and start creating. »
- Index : « On Mixkit, we have a specific license for each of our item types. » Licences listées : Stock Video « Free License » et « Restricted License », Stock Music, Sound Effects, Video Templates et Art, chacune avec une « Free License ».
- CGU : « Your use of our Items is subject to the applicable Mixkit License. »

**Verdicts** : usage commercial des templates et absence d'attribution **Confirmé** par la page catalogue. La licence « Restricted » existe mais vise la catégorie Stock Video (**Nuancé**). Les restrictions de la « Video Templates Free License » sont **non vérifiables**, faute d'avoir pu lire le texte.

### 2.10 Freesound

**Pages lues** : FAQ (freesound.org/help/faq/, 20:35:54, aide officielle non datée ; la section IA mentionne juillet 2026) ; Terms of use (freesound.org/help/tos_web/, 20:35:54, non exploitées pour les licences).

**Citations**
- « freesound lets the user select one of three licenses for their sounds. And, we used to have a 4th license, which complicates matters. » ; liens vers CC0 1.0, CC BY 4.0 et CC BY-NC 4.0.
- « for the "zero" license you can do pretty much what you want with the sound […] For "attribution" you should always mention the original creators of the sounds when you use them. "Noncommercial" works like attribution, but you can't earn any money with the piece of work you create! »
- Ancienne licence Sampling+ : « you can do pretty much what you could do with the attribution noncommercial license, but additionally you can't make commercial advertisement with the sound. »
- IA : « as of July 2026 Freesound has introduced a new Generative AI preferences panel ».

**Verdicts** : les trois licences sont **Confirmées**, et Sampling+ subsiste sur d'anciens sons. « BY-NC exclut la publicité » : **Nuancé**. La FAQ interdit de « earn any money » ; l'interdiction explicite de la publicité ne figure que pour Sampling+. **Inférence :** une publicité bancaire est un usage lucratif, donc exclu en BY-NC.

### 2.11 Jitter

**Pages lues** : Pricing en annuel (jitter.video/pricing/, 20:38:08) et en mensuel (20:42:18) ; accueil (20:38:11). Les CGU sont **bloquées** (jitter.notion.site).

**Citations**
- Gratuit : « $0 For beginners. Get started with motion for personal projects. » ; « 720p, 30fps export » ; « You can use the free plan indefinitely and upgrade to the Pro or Max plans to remove the watermark from your exported files ».
- Prix : « Pro $15 per editor / month billed annually » ; « $19 per editor / month billed monthly » ; Max 35 $ en annuel, 49 $ en mensuel ; Ultra 59 $ en annuel, 89 $ en mensuel ; « Displayed prices are in US Dollars (USD) and exclusive of VAT and other taxes ».

**Verdicts** : filigrane et 720p en gratuit **Confirmé** ; prix **Corrigé** (15 $ ou 19 $, et non 12 à 15 $) ; licence commerciale du plan Pro **non vérifiable**, car les pages de prix lues ne contiennent aucune clause de licence. « personal projects » est une formule commerciale, pas une clause lue.

### 2.12 Spline

**Non vérifiable.** `https://www.spline.design/pricing` répond 307 vers `https://spline.design/pricing`, hôte non autorisé (navigateur : ERR_TUNNEL_CONNECTION_FAILED, 20:38:02). Ni les prix ni la licence des fichiers communautaires n'ont été lus.

### 2.13 Cavalry (Canva)

**Pages lues** : « Welcoming MangoAI and Cavalry… » (www.canva.com/newsroom/news/mangoai-cavalry-acquisition/, 20:38:46) ; « Design in motion: Canva expands professional creative ecosystem with Cavalry » (www.canva.com/newsroom/news/cavalry/, 20:38:09 ; signé Duncan Clark) ; liste du newsroom (20:39:25), où Cavalry n'apparaît pas parmi les articles récents. Aucune date de publication n'est affichée ni présente dans les métadonnées lues. `cavalry.scenegroup.co` redirige (301) vers `https://cavalry.studio`, non autorisé.

**Citations**
- « Canva has acquired Cavalry and MangoAI, expanding our professional creative suite and AI capabilities. »
- « Everything that is free in Cavalry today will remain free. Our focus is on expanding access while continuing to invest in the depth professionals rely on. »

**Verdicts** : rachat **Confirmé** ; date du 24/02/2026 **non vérifiable**. La gratuité de Cavalry Pro pour les individus, usage commercial compris, au 16/04/2026, est **non vérifiable** : aucune page officielle lisible ne le dit, et l'article du newsroom de Canva que cite le rapport affirme seulement que ce qui est gratuit le restera. Le prix antérieur de 192 £/an est également **non vérifiable**. L'URL officielle actuelle semble être `cavalry.studio` (redirection observée, contenu non lu).

## 3. Conséquences pour AFG Bank Gabon et Cloud Communication

Hypothèse rappelée : la banque compte plus de 50 salariés et réalise plus de 10 M$ de chiffre d'affaires. Ce qui suit découle uniquement des citations ci-dessus ; les inférences sont signalées.

- **Envato Elements.**
  - Le graphiste interne de la banque relève de l'abonnement Enterprise : « You need an Enterprise subscription if (i) the organisation you use Envato Elements for has 50 or more employees ».
  - **Inférence :** cette formule pourrait aussi viser l'agence qui travaille pour la banque ; à faire confirmer par écrit par Envato.
  - Chaque film doit être terminé, et livré au client, pendant l'abonnement. Il faut une licence par projet, informer la banque des conditions de sous-licence et ne pas livrer de fichiers sources dont l'élément est extractible.
  - La musique Envato est interdite à la TV, à la radio et en streaming TV ou VOD ; les effets sonores restent autorisés.
  - Interdit : faux témoignage ou « sensitive subjects » avec une personne d'une banque d'images.
- **Motion Array.**
  - La banque, plus de 50 salariés, doit prendre une licence Business.
  - L'affichage extérieur exige un accord avec Motion Array.
  - Règle la plus stricte, celle de la FAQ de 2026 : publier publiquement avant toute résiliation ; une vidéo privée ou non répertoriée ne compte pas.
  - Le statut de l'agence est contradictoire : « creative agencies of any size » (aide sur les plans, 2025) contre « the size of your client's company does not affect your licensing » (aide sur le travail client). À clarifier avec Motion Array.
- **Epidemic Sound.**
  - La banque n'est éligible ni à Pro ni à Business. Il lui faut Business Plus (jusqu'à 25 M$) ou Enterprise (plus de 25 M$, ou entité publique) ; le tableau officiel ne coche la TV et la radio que pour Enterprise.
  - L'agence ne peut prendre Business que si elle réalise moins de 5 M$ et que ses clients réalisent moins de 50 M$.
  - Le plan Pro exclut la publicité TV et limite les campagnes à « an online campaign » ; il exclut aussi les entreprises de plus de 10 M$.
  - Ce qui a été publié pendant l'abonnement reste couvert.
- **Artlist.**
  - Plus de 50 salariés impose Max Business (399 $/mois en annuel, 7 membres) ou Enterprise.
  - L'affichage extérieur n'est couvert qu'en Max Business ou Enterprise.
  - En diffusion TV, des droits de reproduction mécanique ou d'exécution publique peuvent être réclamés à la banque ou à l'agence.
  - Sujet délicat : ne pas montrer le modèle négativement et ajouter une mention du type « Stock footage, posed by model ».
- **LottieFiles.**
  - Les animations publiques gratuites sont utilisables sur le site et l'app de la banque sans crédit obligatoire. Les redistribuer, par exemple en livrant les fichiers, impose de les laisser sous la Lottie Simple License.
  - Créer ou modifier des animations avec les services LottieFiles pour un usage commercial ou pour un client exige un plan Team, Team+ ou Enterprise (Enterprise au-delà de 10 utilisateurs par espace de travail).
- **Rive.**
  - Si la banque utilise elle-même Rive, le plan Enterprise est obligatoire (plus de 10 M$, sociétés mères et affiliées comprises) : 1 440 $ par siège et par an.
  - **Inférence :** l'agence en est dispensée si son propre chiffre d'affaires est inférieur à 10 M$.
  - Les fichiers du Marketplace sont sous CC BY 4.0 (**Inférence :** créditer l'auteur).
- **Animation Composer (Mister Horse).**
  - Usage commercial, diffusion TV et travail client autorisés, version gratuite comprise.
  - Un seul utilisateur et deux appareils par licence.
  - Ne jamais livrer les éléments comme template ou fichier source réutilisable.
- **Mixkit.**
  - Les templates vidéo sont présentés comme utilisables commercialement sans attribution, mais le texte de la licence n'a pas pu être lu.
  - **Inférence :** conserver une capture de la licence au téléchargement et éviter les vidéos de stock sous licence « Restricted ».
- **Freesound.**
  - En publicité, utiliser le CC0, ou le CC BY avec crédit à l'auteur.
  - **Inférence :** exclure le CC BY-NC (« can't earn any money ») et le Sampling+ (« can't make commercial advertisement »).
- **Jitter.** Gratuit inutilisable pour une diffusion de marque, à cause du filigrane et du 720p. La licence commerciale des plans payants n'a pas été vérifiée.
- **aescripts, Animography, Spline, Cavalry (gratuité).** Aucune clause n'a été lue : ne rien engager sur ces outils avant lecture de leurs conditions.
