# CRONOS Presence V2 — Le courant englobant (18 décembre 2026)

## Lancement
Ouvrir `public/cronos-presence-v2.html` dans Chrome/Edge avec l'accélération graphique activée. Aucun CDN, build, compte ni clé. En développement Vite, accéder à /cronos-presence-v2.html. Les vues antérieures restent intactes.

## Provenance
Base : branche feat/cronos-presence-ferrofluid-20261123, commit 16b15d170871e983ffe3ce089af4d9997ad0fb69. Les six JPG de src/assets/images ont été récupérés et leurs empreintes Git vérifiées :
- ferrofluid_hemispheres_1788368385698.jpg : d5167715d5eaefdd78cc04834e19a5ba78669e42
- hemispheric_bridge_core_1788368400168.jpg : a81ab6f4f1e9bc945714790e80b2ab1455a83dbf
- ferrofluid_vessel_1788367701405.jpg : 8d296657824ce6dcc4d9d32e1babba2cfbb9e02e
- ferrofluid_vessel_final_1788368078499.jpg : e32621cc22c81ae02df81f3cb9d989595249aa51
- core_consciousness_1788367719136.jpg : b60cdacc907408d5ca8fb6d609683c110abac84c
- core_consciousness_final_1788368098811.jpg : 13249c3f5541873437d632db1f26c0d5f0748a57

Le document ATLAS_OLYMPUS_CHRONOS_VISION_v0.2.md a été retrouvé et lu dans les fichiers personnels sauvegardés (pas sur GitHub) : continuité temporelle, navigation multi-échelle, distinction état observé/simulé, conservation de l'existant. La présente interprétation artistique suit la vision exprimée le 18 décembre.

Références : Aetheris (https://ai.studio/apps/f9e2f94f-56da-4225-86c3-66b60df46cdf), inaccessible lors du contrôle ; aucun shader ni source repris. Kinetic Alien (https://github.com/madhuramyadav/ferro-fluid-audio-visualizer) : documentation consultée, morphologies et réactivité sonore, sans copier le code. Cosmic Web Explorer (https://github.com/nicosmo/cosmic_web_explorer) : modèle pédagogique 2LPT/quasi-N-body, inspiration visuelle ; pas de réutilisation de la simulation gravitationnelle.

## Implémentation
- Cinq formes avec mixage continu des coordonnées 3D ; champ externe conservé, ovoïde optique, hémisphères asymétriques en obsidienne, pont diffus, galaxies stylisées et projection W.
- Quatre programmes GLSL ES 3.00 : raymarching SDF, filaments instanciés, particules, impulsion centrale. Le mouvement des filaments est procédural et calculé dans le vertex shader ; pas de solveur de physique de poils/GPGPU à état persistant.
- Trois budgets : 6k/4k, 24k/14k, 48k/28k filaments/points ; résolution limitée 1440 × 900 et profil léger plafonné à environ 30 FPS. Pas de textures lourdes ni dépendances externes. Le rendu reste une approximation stylisée du verre et du ferrofluide.
- Navigation orbitale, zoom, morphing, mode immersion, pause, impul­sion sonore originale optionnelle (Web Audio, pas de capture micro).
- Contrat conservé : window.CronosPresence.setState({state:"thinking",agent:"HERMES",source:"live",amplitude:0.5,progress:0.7}); CustomEvent "cronos:presence" et postMessage de même origine (sauf file://). Signal reçu = événement, pas preuve d'un runtime connecté. Expiration 15 s. Aucun bus Hermes raccordé ni action agentique.

## Validation et limites
Les quatre paires GLSL ont compilé et lié, rendu hors écran avec OpenGL ES 3.2 Mesa logiciel, zéro erreur GL sur les quatre passes ; capture de la forme conscience inspectée. Syntaxe JS validée par Node. Chromium était absent/inexécutable dans l'environnement : tests navigateur et tests GTX 1650 à effectuer. Le shader est une création procédurale, non une simulation scientifique ; les paramètres W ne représentent pas une dimension mesurée. Aucun FPS matériel ou VRAM garanti. Le pipeline d'origine et sa page de présence restent inchangés.
