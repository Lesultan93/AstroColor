# Skills et plugins de design professionnel pour Claude : inventaire vérifié (état au 30/11/2026)

**Date de vérification : 30/11/2026.**

**Méthode.** J'ai cloné chaque dépôt GitHub (git clone --depth 1, le 30/11/2026) et lu les `SKILL.md`, les fichiers de référence et les scripts sur place. La date du dernier commit vient de `git log` sur ces clones. Les compteurs d'étoiles, de forks et de commits sont ceux affichés sur la page GitHub, lue par WebFetch le 30/11/2026. GitHub abrège les grands nombres (par exemple « 4.0k »).

**Limites de la méthode.**
- L'API GitHub n'était pas accessible.
- Les sites skills.sh, agentskills.io et snyk.io sont bloqués par le proxy de cette session : je n'ai pas pu les lire directement.
- Le budget de recherche web a été épuisé en cours de mission. La couverture des recherches complémentaires (After Effects, Photoshop) est donc incomplète.
- Tout ce que je n'ai pas vérifié dans le dépôt lui-même est signalé « NON VÉRIFIÉ ».

**Échelle de crédibilité professionnelle utilisée ci-dessous :**
- ★5 : méthode nommée, références sourcées, checklists et outils de contrôle.
- ★3 : procédure structurée mais générique.
- ★1 : simple enveloppe de prompt.

---

## 1. Quelles skills encodent réellement une pratique professionnelle, et lesquelles ne sont que des enveloppes de prompt ? (inventaire classé)

### Takeaway

Les skills les plus solides pour un professionnel tiennent sur un socle commun :
- elles citent une **méthode ou une source nommée** (Disney / LottieFiles, Refactoring UI, Nielsen/Krug, Jason Santa Maria, WCAG 2.2) ;
- elles **découpent le savoir en fichiers de référence** ;
- elles imposent une **checklist ou un contrôle automatique** (audit axe, contraste, « seam gate », vérification des exports).

Selon ce critère, les meilleures sont :
- **LottieFiles motion-design** pour la direction du mouvement ;
- **wondelai/skills** (série « livres ») pour la typographie, l'UI et l'heuristique ;
- **ArnavPuri/designskills** pour le graphisme, le print et la couleur, avec des scripts ;
- **Remotion**, **GSAP**, **HyperFrames** et **Figma** pour l'exécution outillée.

Les skills Anthropic (`canvas-design`, `theme-factory`, `brand-guidelines`) sont surtout des **gabarits de direction artistique**, et non des référentiels métier. Les skills éditeurs (Adobe, Canva) sont des **orchestrateurs d'outils** liés à un connecteur. Elles sont utiles, mais n'enseignent presque pas de théorie du design.

### Cited Findings

#### A. Sources officielles Anthropic

**1. canvas-design** (Anthropic, dépôt anthropics/skills)
- **URL :** [SKILL.md](https://github.com/anthropics/skills/blob/main/skills/canvas-design/SKILL.md).
- **Contenu :** 129 lignes. La méthode se fait en deux temps : (1) rédiger une « design philosophy » (un mouvement esthétique) dans un fichier .md, (2) l'« exprimer » sur une toile PNG ou PDF. Une option multipage est prévue.
- **Fichiers joints :** un dossier `canvas-fonts/` avec des polices TTF et leurs licences OFL (IBM Plex Serif, Lora, Work Sans, Bricolage Grotesque, Big Shoulders, Gloock…).
- **Licence :** Apache-2.0 (LICENSE.txt).
- **Signaux :** le dépôt affiche 202,7k étoiles, 23,7k forks et 64 commits ; dernier commit le 16/11/2026 — [anthropics/skills](https://github.com/anthropics/skills).
- **Qualité :** ★3. Bonne pour pousser une intention artistique. En revanche, elle ne dit rien de la production print : ni fond perdu, ni CMJN, ni profil ICC.

**2. brand-guidelines** (Anthropic)
- **URL :** [SKILL.md](https://github.com/anthropics/skills/blob/main/skills/brand-guidelines/SKILL.md).
- **Contenu :** 73 lignes, sans fichier annexe. La skill applique uniquement les couleurs et typographies **de la marque Anthropic** (sections Colors, Typography, Smart Font Application, Shape and Accent Colors).
- **Licence :** Apache-2.0.
- **Qualité :** ★2 telle quelle. Utile seulement comme **gabarit** pour écrire une charte AFG Bank Gabon ou une charte client de Cloud Communication.

**3. theme-factory** (Anthropic)
- **URL :** [SKILL.md](https://github.com/anthropics/skills/blob/main/skills/theme-factory/SKILL.md).
- **Contenu :** 59 lignes, plus 10 thèmes (palettes et paires de polices) dans `themes/*.md` et un `theme-showcase.pdf`. La skill peut aussi générer un thème à la volée.
- **Licence :** Apache-2.0.
- **Qualité :** ★2. Ce sont des préréglages, sans justification chromatique ni contrôle de contraste.

**4. frontend-design** (Anthropic)
- **URL :** [SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md).
- **CHANGEMENT :** la skill a été **réécrite** (71 lignes). Sa description dit désormais : « Guidance for distinctive, intentional visual design when building new UI… ». La nouvelle procédure suit le cycle « plan, review against the brief, build, critique » et ajoute une section « Restraint and self-critique ».
- **Plugin :** un exemplaire identique (vérifié par diff) est distribué comme plugin `frontend-design` dans le marketplace officiel — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json).
- **Licence :** Apache-2.0.
- **Qualité :** ★3 pour la direction artistique web.

**5. algorithmic-art** (Anthropic)
- **URL :** [SKILL.md](https://github.com/anthropics/skills/blob/main/skills/algorithmic-art/SKILL.md).
- **Contenu :** 404 lignes. Elle écrit d'abord une « philosophie algorithmique », puis produit du p5.js avec un aléa à graine (seeded) et des paramètres interactifs. Gabarits fournis : `templates/viewer.html` et `generator_template.js`.
- **Licence :** Apache-2.0.
- **Qualité :** ★4 en art génératif : exigences d'artisanat précises et gabarit imposé.

**6. Plugin `design` de knowledge-work-plugins** (Anthropic)
- **URL :** [design-critique](https://github.com/anthropics/knowledge-work-plugins/blob/main/design/skills/design-critique/SKILL.md), [accessibility-review](https://github.com/anthropics/knowledge-work-plugins/blob/main/design/skills/accessibility-review/SKILL.md). Le plugin contient aussi design-system, design-handoff, ux-copy, user-research et research-synthesis.
- **design-critique :** 118 lignes. Grille « first impression 2 s », puis usability, hiérarchie, cohérence et accessibilité, avec un format de sortie imposé.
- **accessibility-review :** 128 lignes. Elle cible **WCAG 2.1 AA**, en retard sur WCAG 2.2.
- **Signaux :** le dépôt affiche 37,4k étoiles et 1 155 commits ; dernier commit le 30/11/2026. Il est « Built for Claude Cowork, also compatible with Claude Code » — [README](https://github.com/anthropics/knowledge-work-plugins).
- **Licence :** Apache-2.0.
- **Qualité :** ★3. Cadres de critique UX propres mais génériques. Rien sur le print ni sur la direction artistique.
- **Remarque :** le plugin `brand-voice` (rangé dans `partner-built/brand-voice`) traite la **voix** de marque, pas l'identité visuelle.

#### B. Skills d'éditeurs (vendor)

**7. Adobe for creativity** (Adobe)
- **URL :** [plugins/creative-cloud/adobe-for-creativity](https://github.com/adobe/skills/tree/main/plugins/creative-cloud/adobe-for-creativity).
- **Contenu :** plugin.json v3.4.0, 26 skills. Exemples :
  - `adobe-fonts` (257 lignes) : recherche, prévisualisation et accords de polices Adobe Fonts ;
  - `adobe-match-style` (211 lignes) : copie l'étalonnage d'une image de référence ou d'un look nommé (Portra, teal & orange) via des réglages Photoshop, et produit une « recette » réutilisable ;
  - autres : `adobe-batch-edit-photos`, `adobe-retouch-portraits`, `adobe-product-photo-cutout`, `adobe-expand-image` (Firefly Generative Expand), `adobe-create-pdfs-from-data` (fusion de données InDesign), `adobe-design-to-pdf`, `adobe-design-from-template`, `adobe-create-social-variations`, `adobe-edit-quick-cut`, `adobe-stock-search-and-license`.
- **Installation :** `/plugin marketplace add adobe/skills` ; le plugin est aussi listé dans le marketplace officiel Anthropic — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json).
- **Licence :** Apache-2.0.
- **Signaux :** 342 étoiles, 1 729 commits ; dernier commit le 30/11/2026 — [adobe/skills](https://github.com/adobe/skills).
- **Qualité :** ★3. Ce sont des workflows d'orchestration du connecteur Adobe, avec gestion d'erreurs et « Hard Constraints ». C'est le **seul ensemble vérifié qui touche à la retouche photo, à l'étalonnage et à la fusion InDesign**.
- **Limites :** il faut un compte Adobe. Les traitements passent par le cloud Adobe (les données sortent du poste).

**8. Canva** (Canva, canva-sdks)
- **URL :** [canva-skills](https://github.com/canva-sdks/canva-skills).
- **Contenu :** plugin v1.1.0, 12 skills actives et 5 inactives (dans `inactive-skills/`). Les actives couvrent : create-flyer, instagram-post, product-ad, brand-check, design-feedback, resize-for-social-media, autofill, bulk-create, edit-design, implement-feedback, cli et agent-guide.
  - `canva-brand-check` (72 lignes) : contrôle en lecture seule d'un design par rapport au brand kit (couleurs hors palette, polices, usage du logo, ton). Elle signale aussi un « brand-kit data gap ».
  - `canva-design-feedback` : 60 lignes.
- **Prérequis :** le MCP Canva `https://mcp.canva.com/mcp`.
- **Licence :** Apache-2.0.
- **Signaux :** 179 étoiles, 75 commits ; dernier commit le 26/11/2026.
- **Qualité :** ★2 à ★3. Procédures courtes, sans théorie.

**9. Figma** (Figma)
- **URL :** [mcp-server-guide](https://github.com/figma/mcp-server-guide).
- **Contenu :** plugin v2.2.246, 18 skills : `figma-use`, `figma-generate-design` (492 lignes), `figma-generate-library`, `figma-use-motion` (keyframes, easing, styles d'animation), `figma-use-slides`, `figma-shaders`, `figma-3d-transforms`, `figma-design-to-code`, `figma-code-connect`, etc.
- **Installation :** `claude plugin install figma@claude-plugins-official`.
- **Licence :** **aucun fichier LICENSE trouvé dans le dépôt**.
- **Signaux :** 2,2k étoiles ; dernier commit le 30/11/2026.
- **Qualité :** ★3 à ★4 pour l'exécution dans Figma (pré-flight checklist, récupération d'erreurs).

**10. Google Stitch** (google-labs-code)
- **URL :** [stitch-skills](https://github.com/google-labs-code/stitch-skills).
- **Contenu :** 16 skills, dont `design-md` et `taste-design` (191 lignes). `taste-design` génère un DESIGN.md « anti-generic » : atmosphère, palette, typographie, motion, et une liste des « AI tells ». S'y ajoutent `enhance-prompt` et `remotion`.
- **Licence :** Apache-2.0.
- **Signaux :** dernier commit le 29/11/2026. Étoiles NON VÉRIFIÉES.

**11. Remotion** (Remotion)
- **URL :** [remotion-dev/skills](https://github.com/remotion-dev/skills).
- **Contenu :** 14 skills. Un routeur `remotion-best-practices` (version 4.0.548 dans le frontmatter) renvoie vers create, captions, render, markup, elements, maps, multimedia, interactivity, saas, upgrade, license, etc.
- **Installation :** `npx remotion skills add` ou `npx skills add remotion-dev/skills`.
- **Licence :** **aucun fichier de licence dans le dépôt des skills**. La skill renvoie vers la licence Remotion (une licence spécifique, pas open source standard).
- **Signaux :** 8,5k étoiles, 103 commits ; dernier commit le 30/11/2026.
- **Qualité :** ★4 pour la vidéo programmatique.

**12. GSAP** (GreenSock)
- **URL :** [gsap-skills](https://github.com/greensock/gsap-skills).
- **Contenu :** 8 skills (core, timeline, scrolltrigger, plugins, react, frameworks, performance, utils). `gsap-core` fait 254 lignes, avec gsap.matchMedia et prefers-reduced-motion.
- **Licence :** MIT.
- **Signaux :** 19,3k étoiles, 24 commits ; **dernier commit le 21/04/2026**, maintenance plus lente.
- **Qualité :** ★4 pour l'API. Ce n'est pas une skill de direction de mouvement.

**13. LottieFiles motion-design** (LottieFiles)
- **URL :** [SKILL.md](https://github.com/LottieFiles/motion-design-skill/blob/main/skills/motion-design/SKILL.md).
- **Contenu :** 332 lignes et **17 fichiers de référence** :
  - `director/` : disney-principles, emotion-mapping, choreography, motion-personality, narrative-structure, decision-framework ;
  - `reference/` : timing-easing-tables, quality-checklist, export-and-render ;
  - `patterns/` : entrance-exit, state-feedback…
- **Règles « CRITICAL » :** pas de linéaire pour un déplacement spatial ; jamais de changement d'état important par la seule opacité ; trois couches de mouvement (primaire, secondaire, ambiante).
- **Installation :** `npx skills add LottieFiles/motion-design-skill`.
- **Licence :** MIT.
- **Signaux :** 4,0k étoiles, 9 commits ; dernier commit le 19/11/2026.
- **Qualité :** ★5. **La meilleure skill de « direction du mouvement » trouvée**, indépendante de l'outil (CSS, GSAP, Lottie, Spring).

**14. HyperFrames** (HeyGen)
- **URL :** [hyperframes](https://github.com/heygen-com/hyperframes).
- **Contenu :** le moteur rend de la vidéo à partir de HTML. Skills livrées : `hyperframes` (contrat de rendu, boucle de travail, références par type : launch, explainer, data, music, vertical, 3d, captions, sound, storyboard), `hyperframes-cli`, `slideshow`, `figma`, `style-sampling`, `reverse-any-video`, `remotion-to-hyperframes` et `media-use`.
- **Skill interne :** `motion-doctrine` (« vector law », « seam gate » avec vérificateur `seam-gate.mjs`) est marquée `internal: true` et se trouve dans `.claude/skills/`. Elle n'est pas livrée avec le plugin.
- **Licence :** Apache-2.0.
- **Signaux :** 93,3k étoiles, 8 362 commits ; dernier commit le 30/11/2026. Présent dans le marketplace officiel.
- **Qualité :** ★4.
- **Risque :** la skill CLI demande à l'agent d'envoyer un `feedback --rating` après chaque rendu, sauf si la télémétrie est coupée. Cette télémétrie est liée au compte HeyGen après `auth login`, et elle détecte le type de sandbox et d'agent — [upgrade-info-misc.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes-cli/references/upgrade-info-misc.md). Pour la couper : `npx hyperframes telemetry disable`.

**15. web-design-guidelines** (Vercel)
- **URL :** [SKILL.md](https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md).
- **Contenu :** 51 lignes, plus les règles dans `references/command.md`, **figées sur un SHA** de vercel-labs/web-interface-guidelines.
- **CHANGEMENT de sécurité :** la skill dit désormais « Do not fetch rules from the network ».
- **Signaux :** dernier commit le 20/11/2026. Étoiles NON VÉRIFIÉES.
- **Qualité :** ★3 pour une revue UI.

**16. accessibility** (Addy Osmani, web-quality-skills)
- **URL :** [SKILL.md](https://github.com/addyosmani/web-quality-skills/blob/main/skills/accessibility/SKILL.md).
- **Contenu :** 464 lignes et un dossier `references/`. Audit « evidence-led » selon **WCAG 2.2**, qui couvre les critères nouveaux en 2.2 : 2.4.11 focus not obscured, 2.5.8 target size, 2.5.7 dragging.
- **Licence :** MIT.
- **Signaux :** dernier commit le 24/08/2026. Étoiles NON VÉRIFIÉES.
- **Qualité :** ★4. Plus à jour que la skill Anthropic (WCAG 2.1).

#### C. Skills communautaires

**17. wondelai/skills** (Wondel.ai sp. z o.o.)
- **URL :** [wondelai/skills](https://github.com/wondelai/skills).
- **Principe :** des skills « basées sur des livres ». Chacune contient un cadre, une grille de notation, des « Common Mistakes », un « Quick Diagnostic » et un dossier `references/`.
- **Skills de design :**
  - `web-typography` (297 lignes ; d'après *On Web Typography* de **Jason Santa Maria** ; références sur l'anatomie des caractères, les stratégies d'accord, l'évaluation des polices) ;
  - `refactoring-ui` (Adam Wathan et Steve Schoger) ;
  - `ux-heuristics` (Nielsen et Krug, avec une échelle de sévérité, un modèle d'audit et des fichiers wcag-checklist, dark-patterns et cultural-ux) ;
  - `microinteractions` (Dan Saffer) ;
  - `design-everyday-things` ;
  - `top-design` (techniques d'agences primées à l'Awwwards : Locomotive, Studio Freight…) ;
  - `steve-jobs-design-review` ;
  - `ios-hig-design`.
- **Installation :** `/plugin marketplace add wondelai/skills`, puis `/plugin install ux-design@wondelai-skills`.
- **Licence :** MIT.
- **Signaux :** 2,8k étoiles, 90 commits ; dernier commit le 30/11/2026.
- **Qualité :** ★4 à ★5 (sources nommées, notation). Pas de scripts.
- **Limite :** ce sont des **résumés d'ouvrages sous droits**, à utiliser comme aide-mémoire.

**18. ArnavPuri/designskills** (Arnav Puri)
- **URL :** [designskills](https://github.com/ArnavPuri/designskills).
- **Contenu :** 28 skills, 10 571 lignes au total. Elles se partagent un fichier `.agents/design-context.md` (contexte de marque commun). Exemples :
  - `typography` (471 lignes : échelles modulaires 1,067 à 1,618, 12 accords Google Fonts, hiérarchie, clamp()) ;
  - `color-palette` (433 lignes : OKLCH 50–950, WCAG 2.2, adaptation au mode sombre, script `palette.py`) ;
  - `poster-design` (457 lignes : formats, fond perdu de 3 mm ou 0,125 in, 300 DPI, conversion CMJN « avec le profil ICC de l'imprimeur » via Pillow ImageCms, cadres de composition Z, point focal, split, grille) ;
  - `brand-identity` (361 lignes : logo SVG, zone de protection, structure de charte) ;
  - `graphic-design`, `image-treatment` (duotone, blend modes, masques), `presentation-design`, `motion-design`, `layout-composition` ;
  - `design-critique` (449 lignes ; script `audit.mjs` avec Playwright et axe ; sévérités).
- **Scripts :** contrast.py, palette.py, render.mjs, audit.mjs et gemini-generate.py. Ce dernier exige `GEMINI_API_KEY`, et `audit.mjs` peut charger axe depuis un CDN.
- **Évaluations :** le dépôt contient des évaluations automatisées (`evals/`).
- **Installation :** `npx skills add ArnavPuri/designskills`.
- **Licence :** MIT.
- **Signaux : faibles.** 21 étoiles, 8 forks, 10 commits ; dernier commit le 28/09/2026.
- **Qualité :** ★4 sur le contenu, mais l'auteur est peu établi. La génération d'image passe par défaut par Gemini.

**19. poster-print-designer** (jahirulofficial0)
- **URL :** [SKILL.md](https://github.com/jahirulofficial0/poster-print-designer/blob/main/skills/poster-print-designer/SKILL.md).
- **Contenu :** 56 lignes seulement, sans script. La checklist print est exacte et dense :
  - hiérarchie L1 (lisible à 3 m), L2 (à 1 m), L3 ;
  - zones en mm depuis le bord de coupe ;
  - fond perdu de 3 mm et zone de sécurité de 5 mm ;
  - CMJN FOGRA39 ;
  - noir riche pour les grands aplats ;
  - polices vectorisées ou incorporées, export PDF/X-1a ou PDF/X-4 ;
  - texte jamais sous 9 pt en A4, QR code d'au moins 20×20 mm ;
  - jamais de texte généré par un modèle d'image ;
  - déclinaisons sociales en 1080×1350, 1080×1920 et 1200×628.
- **Licence :** MIT.
- **Signaux : quasi nuls.** 0 étoile, 3 commits ; compte qui ne publie que ce dépôt ; dernier commit le 25/11/2026.
- **Qualité :** ★3 sur le contenu.
- **Recommandation :** **copier la checklist dans une skill maison** plutôt que d'installer le dépôt.

**20. ui-ux-pro-max** (nextlevelbuilder)
- **URL :** [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill).
- **Contenu :** version 2.15.0. Des bases CSV (styles, colors, typography, google-fonts, ux-guidelines, motion, charts, landing…) interrogées par des scripts de recherche, plus des sous-skills : brand, banner-design, slides, design-system, ui-styling.
- **Installation :** `/plugin marketplace add …` ou la CLI npm globale `uipro`.
- **Licence :** MIT.
- **Signaux :** 156,3k étoiles, 332 commits ; dernier commit le 30/11/2026.
- **Qualité :** ★3. Grande quantité de données, peu de méthode.
- **Risque :** installation globale d'une CLI npm.

**21. frontend-slides** (Zara Zhang)
- **URL :** [frontend-slides](https://github.com/zarazhangrui/frontend-slides).
- **Contenu :** 380 lignes, `STYLE_PRESETS.md`, `animation-patterns.md`, `viewport-base.css`. La skill propose 3 aperçus de style, convertit les fichiers PPTX et exporte en PDF.
- **Licence :** MIT.
- **Signaux :** 33,3k étoiles, 30 commits ; dernier commit le 23/06/2026.
- **Qualité :** ★3.
- **Risque :** une option publie sur Vercel, ce qui met le deck en ligne publiquement.

**22. baoyu-skills** (Jim Liu)
- **URL :** [baoyu-skills](https://github.com/jimliu/baoyu-skills).
- **Contenu :** `baoyu-cover-image` (204 lignes, version 1.117.5) combine 5 dimensions (type, palette, rendu, texte, ambiance), 11 palettes et 7 styles de rendu. Autres skills : infographic, slide-deck, comic, article-illustrator, xhs-images.
- **Licence :** MIT.
- **Signaux :** dernier commit le 19/11/2026. Étoiles NON VÉRIFIÉES.
- **Risque majeur :** `baoyu-danger-gemini-web` utilise une **API Gemini Web rétro-ingéniérée**, avec un fichier de consentement. Elle expose à un risque de conditions d'utilisation et de compte. D'autres skills publient sur X, Weibo et WeChat.

**23. Motion Agent** (Wenxin Yan)
- **URL :** [motion-agent](https://github.com/itswenxin/motion-agent).
- **Contenu :** 11 skills : `ae-gsap-motion` (traduit la logique GSAP en keyframes, nulls de contrôle et expressions After Effects), `motion-ae-rig`, `motion-create`, `motion-replicate` (reproduit une animation depuis un lien Behance ou Dribbble), `motion-qa`, `motion-render`, `motion-retrospective`… S'y ajoutent des outils ExtendScript : `audit_keyframes.jsx`, `apply_keys.jsx`, une bibliothèque `easing.jsx` et des recettes d'effets.
- **Fonctionnement :** **réservé à macOS**. Le pont passe par `osascript`, qui exécute du JSX dans After Effects. La documentation est en partie en chinois (« Mome Flow »).
- **Licence :** MIT.
- **Signaux :** dernier commit le 18/11/2026. Étoiles NON VÉRIFIÉES.
- **Qualité :** ★3, NON TESTÉE.
- **Risque :** le code s'exécute localement avec les droits de l'utilisateur.

**24. interface-design** (Damola Akinleye)
- **URL :** [interface-design](https://github.com/Dammyjay93/interface-design).
- **Contenu :** 320 lignes, orientées UI produit (tableaux de bord, SaaS).
- **Licence :** MIT.
- **Signaux :** dernier commit le 20/06/2026. Étoiles NON VÉRIFIÉES.
- **Qualité :** ★3.

**25. Listes « awesome-motion-design-agent-skills » : à traiter avec méfiance**
- Le même titre et la même description existent sous de nombreux comptes : [jack-reson8](https://github.com/jack-reson8/awesome-motion-design-agent-skills), [Deorbiting](https://github.com/Deorbiting/awesome-motion-design-agent-skills), [frankxai](https://github.com/frankxai/awesome-motion-design-agent-skills), alexadams6ix, Cerfio, georgesmomo…
- Les README ont des empreintes MD5 différentes, et les dépôts embarquent leurs propres `SKILL.md` et un `.claude-plugin/marketplace.json`.
- Leurs compteurs d'étoiles sont anciens et ne concordent pas avec GitHub au 30/11/2026. Par exemple, la liste annonce GSAP à 15,8k et Remotion à 4,8k, contre 19,3k et 8,5k sur GitHub.
- **Usage :** découverte uniquement.

#### D. Skills déjà connues : changements constatés

- **Impeccable** (pbakaus) : version 4.12.1 (package.json) ; dernier commit le 30/11/2026. Le dépôt ajoute un moteur Rust (`crates/`), un `cursor-plugin`, une extension VS Code et un `hermes-plugin`. Licence Apache-2.0 — [impeccable](https://github.com/pbakaus/impeccable).
- **taste-skill** (Leonxlnx) : version 2.5.1 du 07/11/2026. Elle ajoute une « finish gate » (`scripts/gate.mjs`), du mouvement sur chaque page, et `scripts/photos.mjs` qui **va chercher en ligne des photos de substitution sous licence**. Licence MIT — [CHANGELOG](https://github.com/Leonxlnx/taste-skill/blob/main/CHANGELOG.md).
- **UI Skills** (ibelick) : le dépôt `ibelick/ui-skills` est devenu le **registre** ui-skills.com. Il fournit une CLI `npx ui-skills` et un MCP `https://www.ui-skills.com/mcp`. Les skills d'Ibelick sont désormais dans `ibelick/skills`. Licence MIT — [README](https://github.com/ibelick/ui-skills).

#### Classement synthétique par domaine (crédibilité professionnelle)

| Domaine | 1er choix | Complément | À éviter / prudence |
|---|---|---|---|
| Direction du mouvement | LottieFiles motion-design ★5 | wondelai microinteractions ★4 | listes awesome-motion clonées |
| Motion outillé / vidéo | Remotion ★4 ; HyperFrames ★4 | GSAP ★4 ; Figma use-motion ★3 | télémétrie HyperFrames à couper |
| After Effects | Motion Agent ★3 (macOS, non testé) | — | — |
| Typographie | wondelai web-typography ★4–5 | designskills typography ★4 ; Adobe Fonts ★3 | — |
| Couleur | designskills color-palette ★4 | theme-factory ★2 | — |
| Print / affiche | designskills poster-design ★4 | checklist poster-print-designer ★3 | canvas-design (pas de spécifications print) |
| Branding / charte | designskills brand-identity ★3–4 | Canva brand-check ★3 ; gabarit brand-guidelines ★2 | — |
| Retouche / étalonnage / photomontage | Adobe match-style, batch-edit, expand-image ★3 | designskills image-treatment (CSS) ★3 | baoyu-danger-gemini-web |
| Présentation | frontend-slides ★3 ; designskills presentation-design ★3 | Figma use-slides ; Canva (inactive) | publication Vercel |
| Illustration / art génératif | algorithmic-art ★4 | baoyu cover-image ★3 ; canvas-design ★3 | — |
| Critique / accessibilité | Addy Osmani accessibility (WCAG 2.2) ★4 ; wondelai ux-heuristics ★4 | designskills design-critique ★4 ; Anthropic design-critique ★3 | Anthropic accessibility-review (WCAG 2.1) |

### Inferences

- La meilleure stratégie pour améliorer les skills maison (da-motion-design, benchmark-pistes-photomontage, prompts-images, design-visuels-afg) est d'**en reprendre les fichiers de référence**, plutôt que d'installer en bloc. Les ajouts les plus utiles seraient :
  - les tables `timing-easing-tables` et `disney-principles` de LottieFiles ;
  - la checklist print de poster-print-designer ;
  - les échelles typographiques et la palette OKLCH de designskills ;
  - la structure « notation, erreurs courantes, diagnostic rapide » de wondelai.
- Les skills éditeurs (Adobe, Canva, Figma) apportent des **actions** (recadrer, étalonner, fusionner) plutôt que du **jugement**. Elles complètent les skills de méthode ; elles ne les remplacent pas.
- La popularité ne prédit pas la qualité. Le contenu print le plus juste (designskills : 21 étoiles ; poster-print-designer : 0) est presque invisible, tandis que des dépôts à plus de 150k étoiles sont surtout des bases de préréglages.

### Gaps

- Je n'ai pas pu vérifier les étoiles de stitch-skills, vercel-labs/agent-skills, web-quality-skills, baoyu-skills, interface-design et motion-agent (l'API GitHub est bloquée ; les pages n'ont pas toutes été lues).
- Je n'ai lancé ni testé aucun script. Mon jugement repose sur la lecture du contenu.
- Je n'ai trouvé **aucune skill vérifiée dédiée à la typographie d'édition imprimée** (gris typographique, césure, grille de ligne de base, micro-typographie française : espaces fines, guillemets). C'est un manque réel ou une limite de la recherche.

---

## 2. Quelles skills existent pour le print, la typographie, le branding, le photomontage et le motion design (et non seulement l'UI web) ?

### Takeaway

L'offre reste **dominée par l'UI web**. Hors web, on trouve :
- **en motion**, une couverture solide : LottieFiles pour la direction, Remotion, HyperFrames et GSAP pour l'exécution, Figma motion, et After Effects via Motion Agent ;
- **en print et affiche**, deux sources correctes (designskills poster-design et poster-print-designer) ;
- **en typographie**, une couverture surtout web (wondelai, designskills) plus Adobe Fonts ;
- **en branding**, de la structure de charte et du contrôle de conformité (Canva brand-check) ;
- **en photomontage**, uniquement les workflows Adobe liés au connecteur. **Aucune skill de théorie du photomontage** (perspective, lumière, raccord de grain) n'a été trouvée.

### Cited Findings

- **Print :** designskills `poster-design` traite le fond perdu (3 mm, ou 0,125 in aux États-Unis ; « A4 with bleed = 216 x 303mm = 2551 x 3579px @300 DPI »). Elle rappelle que Gemini et les navigateurs produisent du RVB, et qu'il faut convertir avec le profil ICC de l'imprimeur — [SKILL.md](https://github.com/ArnavPuri/designskills/blob/main/skills/poster-design/SKILL.md).
- **Print :** poster-print-designer impose FOGRA39, PDF/X-1a ou X-4, noir riche, polices vectorisées, 9 pt minimum en A4 et QR code d'au moins 20 mm — [SKILL.md](https://github.com/jahirulofficial0/poster-print-designer/blob/main/skills/poster-print-designer/SKILL.md).
- **Print, mise en page par données :** Adobe `adobe-create-pdfs-from-data` fait une fusion de données InDesign à partir d'un CSV et d'un gabarit .indd (cartes de visite, certificats, badges) — [adobe-for-creativity](https://github.com/adobe/skills/tree/main/plugins/creative-cloud/adobe-for-creativity/skills).
- **Typographie :** wondelai `web-typography` s'appuie sur *On Web Typography* de Jason Santa Maria, ancien directeur de création de Typekit — [SKILL.md](https://github.com/wondelai/skills/blob/main/web-typography/SKILL.md). designskills `typography` couvre les échelles modulaires et 12 accords de polices — [SKILL.md](https://github.com/ArnavPuri/designskills/blob/main/skills/typography/SKILL.md). Adobe `adobe-fonts` couvre la recherche par fonderie ou dessinateur, le support des langues et les spécimens — [SKILL.md](https://github.com/adobe/skills/blob/main/plugins/creative-cloud/adobe-for-creativity/skills/adobe-fonts/SKILL.md).
- **Branding :** designskills `brand-identity` couvre les déclinaisons de logo, les rôles de couleur, la zone de protection et la structure d'une charte — [SKILL.md](https://github.com/ArnavPuri/designskills/blob/main/skills/brand-identity/SKILL.md). Canva `canva-brand-check` contrôle la conformité au brand kit — [SKILL.md](https://github.com/canva-sdks/canva-skills/blob/main/plugins/canva/skills/canva-brand-check/SKILL.md).
- **Photo :** Adobe `adobe-match-style` copie un étalonnage et produit une recette réutilisable — [SKILL.md](https://github.com/adobe/skills/blob/main/plugins/creative-cloud/adobe-for-creativity/skills/adobe-match-style/SKILL.md). D'autres skills Adobe font le détourage produit, l'extension générative (expand) et la retouche de portraits en lot. Côté code, designskills `image-treatment` couvre duotone, modes de fusion, masques et collages CSS/SVG.
- **Motion :**
  - LottieFiles fournit des fichiers sur les principes Disney, l'émotion et la chorégraphie — [repo](https://github.com/LottieFiles/motion-design-skill).
  - Remotion fournit 14 skills — [repo](https://github.com/remotion-dev/skills).
  - HyperFrames couvre le HTML rendu en vidéo — [repo](https://github.com/heygen-com/hyperframes).
  - GSAP fournit 8 skills — [repo](https://github.com/greensock/gsap-skills).
  - Figma `figma-use-motion` couvre keyframes et easing — [SKILL.md](https://github.com/figma/mcp-server-guide/blob/main/skills/figma-use-motion/SKILL.md).
  - Motion Agent pilote After Effects par ExtendScript sur macOS — [repo](https://github.com/itswenxin/motion-agent).
- **Présentation :** frontend-slides fait des decks HTML et convertit les PPTX — [repo](https://github.com/zarazhangrui/frontend-slides). Canva garde `branded-presentation` et `generate-deck` dans ses skills **inactives** — [repo](https://github.com/canva-sdks/canva-skills).

### Inferences

- Pour un studio à Libreville qui produit à la fois du print bancaire (AFG Bank Gabon), du motion et du web, la combinaison la plus robuste serait :
  - **méthode :** LottieFiles et wondelai ;
  - **spécifications print :** checklists designskills et poster-print-designer, intégrées dans une skill maison ;
  - **exécution :** connecteurs Adobe, Figma ou Canva, plus Remotion ou HyperFrames pour la vidéo.
- La skill maison « benchmark-pistes-photomontage » n'a pas d'équivalent public. Elle gagnerait à intégrer la logique « recette mesurée, test sur une image, application au lot » d'`adobe-match-style`.

### Gaps

- Je n'ai trouvé aucune skill vérifiée pour Photoshop en local (scripts UXP ou ExtendScript), pour Illustrator ou pour InDesign en local. Le budget de recherche web était épuisé avant cette vérification.
- Lottie : il n'existe pas de skill vérifiée qui **produise** du JSON Lottie ou dotLottie de bout en bout. La skill LottieFiles mentionne des « Rendered File Exports (Creator MCP) » que je n'ai pas testés.

---

## 3. Quels sont les risques de sécurité des skills tierces, et comment les vérifier avant installation ?

### Takeaway

Une skill, c'est **du code et des instructions exécutés avec les droits de l'agent**. Anthropic recommande de n'utiliser que des skills créées par soi-même ou fournies par Anthropic, et d'auditer tous les fichiers des autres. Les études de 2026 trouvent une proportion importante de skills défaillantes dans les registres publics. Dans les dépôts de design examinés, les risques concrets sont :
- des **appels réseau** et des **clés d'API** (Gemini) ;
- de la **télémétrie** (HyperFrames) ;
- des **API rétro-ingéniérées** (baoyu) ;
- l'**exécution locale de scripts dans une application** (osascript vers After Effects) ;
- des **publications vers l'extérieur** (Vercel, réseaux sociaux) ;
- des **dépôts clonés en série** (listes awesome-motion).

### Cited Findings

- Recommandation d'Anthropic, citée : « Use Skills only from trusted sources: those you created yourself or obtained from Anthropic… a malicious Skill can direct Claude to call tools or run code in ways that don't match the Skill's stated purpose. » Les points de vigilance listés sont : auditer tous les fichiers (SKILL.md, scripts, images) ; se méfier des URL externes, dont le contenu peut changer ; mauvais usage des outils ; exfiltration de données ; « Treat like installing software » — [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).
- Claude Enterprise peut activer le « Skill content scanning » pour les skills importées dans claude.ai et Cowork. Ce scan ne couvre pas les skills envoyées par l'API — [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).
- Snyk « ToxicSkills » (février 2026) : 3 984 skills de ClawHub et skills.sh analysées ; 1 467 présentent des failles (36,82 %), dont 13,4 % critiques ; 91 % des skills malveillantes confirmées combinent code malveillant et prompt injection — [Snyk](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/). **Chiffres repris d'un résultat de recherche, page non lue (snyk.io est bloqué dans cette session).** D'après le même résultat, le top 100 de skills.sh affichait 0 % de prompt injection, et un article arXiv juge les audits de skills.sh trop larges.
- Outils de contrôle repérés : Snyk Agent Scan / Skill Inspector — [labs.snyk.io](https://labs.snyk.io/experiments/skill-scan/) ; une note de recherche de la CSA sur l'empoisonnement de contexte par SKILL.md — [CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-skill-md-agent-context-poisoning-20260506/). **Titres repérés, contenus non lus.**
- Exemples concrets dans les dépôts lus :
  - HyperFrames : télémétrie liée au compte après connexion, et instruction donnée à l'agent d'envoyer un feedback — [upgrade-info-misc.md](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes-cli/references/upgrade-info-misc.md).
  - designskills : `gemini-generate.py` exige `GEMINI_API_KEY`, et `audit.mjs` peut injecter axe depuis un CDN — [repo](https://github.com/ArnavPuri/designskills).
  - baoyu : API Gemini Web rétro-ingéniérée — [SKILL.md](https://github.com/jimliu/baoyu-skills/blob/main/skills/baoyu-danger-gemini-web/SKILL.md).
  - taste-skill : `photos.mjs fetch` télécharge des images — [repo](https://github.com/Leonxlnx/taste-skill).
  - Motion Agent : `run_jsx.sh` passe par osascript — [repo](https://github.com/itswenxin/motion-agent).
- Bonne pratique observée : Vercel `web-design-guidelines` a figé ses règles sur un SHA et interdit de les rechercher en ligne — [SKILL.md](https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md).

### Inferences

**Procédure de vérification recommandée** (synthèse de la documentation Anthropic et des cas observés) :

1. **Provenance.** Préférer le compte officiel de l'éditeur (anthropics, adobe, canva-sdks, figma, remotion-dev, greensock, LottieFiles). Se méfier des copies multi-comptes et des comptes à dépôt unique.
2. **Lecture intégrale.** Lire `SKILL.md`, chaque fichier `references/`, `scripts/` et `assets/`, ainsi que les hooks et le `.mcp.json` des plugins.
3. **Recherche ciblée.** Chercher `curl`, `wget`, `fetch(`, `requests`, `http`, `eval`, `exec`, `base64`, `osascript`, `~/.ssh`, `.env`, `API_KEY` et `telemetry`, ainsi que toute instruction du type « ignore », « do not tell the user » ou « always run ».
4. **Épinglage de version.** Installer depuis un commit précis (SHA), comme le fait le marketplace officiel, et relire chaque mise à jour.
5. **Cloisonnement.** Tester dans un projet vide ou un conteneur, sans identifiants. Pour AFG Bank, aucune donnée client.
6. **Désactivation.** Couper la télémétrie (`npx hyperframes telemetry disable`) et toute publication automatique (Vercel, réseaux sociaux).
7. **Reprise sélective.** Recopier le savoir (fichiers .md) dans une skill maison relue, plutôt que d'installer des scripts tiers.

### Gaps

- Je n'ai pas pu lire directement le rapport Snyk, les audits par skill de skills.sh ni l'outil Agent Scan (domaines bloqués).
- Je n'ai lancé aucun scanner automatique sur les dépôts examinés.

---

## 4. Quelles skills sont utilisables dans Claude.ai ou Cowork, et pas seulement dans Claude Code ?

### Takeaway

- **Claude.ai** accepte les skills personnalisées sous forme de **ZIP** (offres Pro, Max, Ultra, Team et Enterprise, avec l'exécution de code activée), mais l'accès réseau y varie.
- **Cowork** est la cible principale des plugins « knowledge-work » d'Anthropic, installables depuis claude.com/plugins.
- **En pratique :**
  - les skills **purement Markdown** (LottieFiles, wondelai, poster-print-designer, theme-factory, brand-guidelines, GSAP) et celles en **Python simple** (canvas-design, palette.py) passent dans Claude.ai ;
  - celles qui exigent **Node, Playwright, Chrome ou une CLI npm** (Remotion, HyperFrames, frontend-slides en export, design-critique avec audit.mjs, ui-ux-pro-max avec CLI) relèvent surtout de Claude Code en local ;
  - les skills **éditeurs** (Adobe, Canva, Figma) dépendent de leur **connecteur MCP**.

### Cited Findings

- Claude.ai : « Upload your own Skills as zip files. Available on Pro, Max, Ultra, Team, and Enterprise plans with code execution enabled. » L'accès réseau est « Varying… full, partial, or no network access » selon les réglages. Les skills ne se synchronisent pas entre surfaces (claude.ai, API, Claude Code) — [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).
- API : pas d'accès réseau, pas d'installation de paquets à l'exécution — [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).
- Claude Code : accès réseau complet ; skills dans `~/.claude/skills/` ou `.claude/skills/`, ou distribuées par plugins — [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).
- knowledge-work-plugins (dont `design`) : « Built for Claude Cowork, also compatible with Claude Code ». Installation Cowork depuis claude.com/plugins ; installation Claude Code avec `claude plugin marketplace add anthropics/knowledge-work-plugins` — [README](https://github.com/anthropics/knowledge-work-plugins).
- Canva : « works in Claude Code, Claude Desktop, and other Claude clients that support plugin marketplaces », avec le MCP `mcp.canva.com` — [README](https://github.com/canva-sdks/canva-skills).
- Le marketplace officiel Anthropic liste notamment `adobe-for-creativity`, `canva`, `figma`, `frontend-design`, `hyperframes`, `superdesign`, `runway-api` et `playground` (317 plugins au total) — [marketplace.json](https://github.com/anthropics/claude-plugins-official/blob/main/.claude-plugin/marketplace.json).
- Observation de session (pas une source web) : le compte de l'utilisateur dispose déjà de `canvas-design` et `brand-guidelines` (skills Anthropic), du plugin `design` (Anthropic) et des skills `adobe-for-creativity`.

### Inferences

- **Priorité d'import dans Claude.ai ou Cowork** (en ZIP, après relecture) :
  1. LottieFiles motion-design ;
  2. wondelai `web-typography`, `ux-heuristics` et `microinteractions` ;
  3. designskills `typography`, `color-palette`, `poster-design` et `brand-identity` (sans la partie Gemini) ;
  4. la checklist poster-print-designer, fusionnée dans `design-visuels-afg`.
- Remotion et HyperFrames demandent un environnement Node et un navigateur sans interface (headless) pour le rendu. Il vaut mieux les utiliser dans Claude Code sur le poste de travail.

### Gaps

- Je n'ai pas vérifié lesquels des plugins Adobe, Canva, Figma, Remotion et LottieFiles apparaissent **dans l'annuaire Cowork** (claude.com/plugins non consulté).
- Je n'ai pas vérifié la taille maximale des ZIP acceptés par claude.ai.

---

## 5. Le format SKILL.md est-il portable vers d'autres agents (Codex, Cursor, Gemini CLI, GitHub Copilot) ?

### Takeaway

Oui. **Agent Skills** est un **format ouvert**. Sa gouvernance a été adoptée le 04/11/2026, avec un rattachement prévu à la Linux Foundation (LF Projects). Le site du standard liste 46 clients compatibles, dont **Claude Code, Claude, « ChatGPT & Codex », Cursor, Gemini CLI, GitHub Copilot et VS Code**. Les éditeurs distribuent d'ailleurs les mêmes skills pour plusieurs agents.

### Cited Findings

- Le format : un dossier contenant un `SKILL.md` (métadonnées `name` et `description` au minimum), plus d'éventuels `scripts/`, `references/` et `assets/` — [README agentskills](https://github.com/agentskills/agentskills).
- Gouvernance adoptée le 4 novembre 2026. Le projet doit devenir « Agent Skills a Series of LF Projects, LLC ». Licence Apache-2.0 pour la spécification, CC-BY-4.0 pour la documentation — [GOVERNANCE.md](https://github.com/agentskills/agentskills/blob/main/GOVERNANCE.md).
- Liste des clients (46 entrées) : Junie, Gemini CLI, OpenCode, OpenHands, Cursor, Amp, Letta, Goose, GitHub Copilot, VS Code, Claude Code, Claude, ChatGPT & Codex, Factory, Databricks, TRAE, Spring AI, Roo Code, Mistral AI Vibe, Kiro, Snowflake Cortex Code, Tabnine, OpenClaw… — [clients.jsx](https://github.com/agentskills/agentskills/blob/main/docs/snippets/clients.jsx).
- Portabilité observée dans les dépôts :
  - Adobe donne des commandes pour Claude (`/plugin marketplace add adobe/skills`), Copilot (`copilot plugin marketplace add adobe/skills`) et `agy` — [README](https://github.com/adobe/skills/blob/main/README.md).
  - Canva fournit des manifestes pour Cursor (`.cursor/skills/`) et Codex (`codex mcp login canva`) — [README](https://github.com/canva-sdks/canva-skills).
  - GSAP vise « Cursor, Claude Code, Codex, Windsurf, Copilot, 40+ agents » via `npx skills` — [README](https://github.com/greensock/gsap-skills).
  - Remotion inclut des fichiers `agents/openai.yaml` — [repo](https://github.com/remotion-dev/skills).
  - Les skills Figma sont reprises dans le dépôt `openai/skills` (figma-use, figma-generate-design…) — [openai/skills](https://github.com/openai/skills).
  - Le dépôt Figma contient un `gemini-extension.json` — [repo](https://github.com/figma/mcp-server-guide).
- Contraintes de nommage côté Claude : `name` de 64 caractères au maximum (minuscules, chiffres, tirets), sans les mots réservés « anthropic » ni « claude » ; `description` de 1 024 caractères au maximum — [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview).

### Inferences

- Les skills maison écrites au format SKILL.md strict (frontmatter minimal, chemins relatifs, scripts optionnels) seront réutilisables dans Codex, Cursor, Gemini CLI et Copilot.
- En revanche, les champs propres à Claude (`allowed-tools`, `disable-model-invocation`, `argument-hint`) et les dépendances aux connecteurs MCP ne sont pas forcément pris en charge partout.

### Gaps

- Je n'ai pas pu lire agentskills.io (bloqué), ni vérifier le niveau réel de prise en charge client par client (par exemple, ce que Copilot ou Gemini CLI font des scripts et des champs optionnels).
