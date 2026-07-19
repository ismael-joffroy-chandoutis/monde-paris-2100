# Plan de rédaction — monde-paris-2100 (interne, ne pas publier)

## Registre
- Dévoicé : cartographie documentée, factuel, aucune position affirmée au nom d'Ismaël.
- Chaque chapitre OUVRE sur un cas concret puis monte en généralité.
- Paradoxes tenus, jamais réduits à une thèse. Pas de grande synthèse de clôture.
- Interdits : tirets cadratins, « ni X ni Y », chiasmes « pas X mais Y » en posture, essai poli, emojis, méta-process (Claude/agents/sessions), anglais dans le corps FR.
- Morton (hyperobjet) = référence légitime. Pharmakon (Stiegler) = demandé explicitement par Ismaël pour l'IA, traiter analytiquement (pas comme SA position).
- Sources en notes de bas de section : (Auteur/Institution, année, lien).
- Marquage épistémique dans le texte : mesuré / modélisé / spéculatif quand ambigu.

## Fichiers du repo public
- README.md (EN, sélecteur bilingue, synopsis + sommaire) / README.fr.md (FR, idem)
- 01-d-ou-l-on-parle.md — pré-industriel (1850-1900, 280 ppm, monde paysan), industrialisation (Fressoz : addition pas transition), Grande Accélération (1950, Steffen), fruitiers migrateurs (Zaka, abricotiers 2023-24, agrumes Bretagne 2025), fin du productivisme (blé plateau 1996, 6/9 limites), ZEC = agentivité (stabilisation en décennies, méthane 12 ans) vs paquebot des mers (2000 ans).
- 02-les-recits-en-presence.md — carbo-fossile / techno-solutionnisme (sotériologie du progrès : Ellul, Illich, Anders, Dupuy) / écologie des limites / hybrides. Miroir SF : Ravage 1943 (dépendance au système, ambiguïté réactionnaire), Soleil Vert 1973, Ministry for the Future 2020. Chaque récit confronté aux données : plan vérifiable vs foi.
- 03-le-tronc-commun-2026-2050.md — ce qui est scellé quel que soit le scénario : ~+2°C France 2030 (TRACC), divergence mers ~5 cm seulement à 2050, adaptation obligatoire, budget 1,5°C épuisé ~2027, pic démographique en vue. 2050 = jalon vécu (lecteur a ~60 ans).
- 04 à 08 : les 5 scénarios. Gabarit commun :
  - Jalon 2050 (état au moment de la bifurcation)
  - Monde 2100 (température, mers, démographie, géopolitique, économie)
  - Paris 2100 (canicules, Seine, bâti, agriculture francilienne, transports)
  - Miami 2100 (mers, assurances, Everglades — attendre rapport mers-miami)
  - Une journée de travail (métiers IA-capturés vs demeurés humains)
  - Ce qui confère du statut (cheval vs diamant ; faire faire vs savoir faire)
  - Regarder un film (4 modes du rapport B.6)
  - L'IA dans ce monde (pharmakon décliné)
  - Ce que disent les experts (avec désaccords nommés)
  - 04-scenario-continuite-degradee.md (~SSP2-4.5, +2,7°C monde, adaptation chaotique, statu quo qui s'effrite)
  - 05-scenario-acceleration-fossile.md (carbo-fossile prolongé, +4°C+, SSP3/5)
  - 06-scenario-techno-feodal.md (technoféodalisme Varoufakis, IA concentrée, géo-ingénierie unilatérale, dépendance totale = servitude)
  - 07-scenario-fragmentation.md (effondrement partiel, bascules franchies : AMOC/Amazonie, replis, résilience locale forcée, Ravage réalisé)
  - 08-scenario-bifurcation-juste.md (désirable en CLÔTURE : SSP1-2.6, ADEME S1/S2, TYFA, justice comme critère : qui profite/décide/est protégé ; montré comme infrastructure vécue, méthode Pitiot ; agroécologie-permaculture-agroforesterie ; train colonne vertébrale)
- 09-l-inconnue-ia.md — transversal court : le spectre complet (sauve/aggrave/existentiel/pétard mouillé), pharmakon, métiers, flux audiovisuels, Sora vs Netflix. Renvoie aux déclinaisons par scénario.
- 10-methode-et-sources.md — méthode (prospective ≠ prédiction, SSP, inspirations France 2100/Pitiot), corpus complet des sources par chapitre, limites.

## Bases (dans recherche/, NE PAS PUBLIER tel quel : notes brutes internes)
- deep-research-principale.json (188 Ko, claims votés)
- recherche-contexte-histoire-ia.md (542 l.)
- recherche-experts-technique.md (677 l.)
- recherche-futurs-desirables.md (396 l.)
- recherche-mers-miami.md (partiel, relance en cours)
- COMPILATION-monde-paris-2100.md (283 Ko master)

## Après rédaction
1. Relecture par l'agent ismael-joffroy-chandoutis (empreinte) avant publication.
2. Images : ~20 vues Paris/Miami via codex GPT Image 2 (prompts depuis les scénarios), images/ + intégration MD.
3. md2html.sh + publish.sh (URL tailnet) + PNG bannière GitHub.
4. Checklist sortie publique github-routing (grep tokens interdits, topics, licence CC BY-SA 4.0, description).
5. gh repo create public + push + URL dans le chat.
