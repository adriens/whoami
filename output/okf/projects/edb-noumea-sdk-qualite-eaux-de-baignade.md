---
type: Project
title: edb-noumea — SDK qualité eaux de baignade
description: 'Package PyPI (stack uv) scraper de la qualité des eaux de baignade à
  Nouméa. Écosystème complet : TUI Go/BubbleTea, dataset Kaggle, live CSV data, graphiques
  a…'
resource: https://pypi.org/project/edb-noumea/
tags:
- civic-tech
- data
- python
- go
- api-fication
- scraping
- open-source
- open-data
- pacifique
- nouvelle-caledonie
- saga
- devrel
- frugal
- maintainer
timestamp: 2025-09
---

Package PyPI (stack uv) scraper de la qualité des eaux de baignade à Nouméa. Écosystème complet : TUI Go/BubbleTea, dataset Kaggle, live CSV data, graphiques automatiques, serveur MCP, expérience 3D Three.js. v0.4.0 mai 2026. Clôturé en décembre 2026 : la refonte du site de la Ville de Nouméa ne permet plus de lire les données et ne présente plus les relevés de pollution — fin de la saga célébrée par une œuvre data-driven cinématique.
- Maintenu de septembre 2025 à décembre 2026 (v0.4.0 mai 2026) — historique quotidien des relevés (E. coli, entérocoques) préservé en CSV versionné, mis à jour par GitHub Actions : https://github.com/adriens/edb-noumea-data
- Finale (décembre 2026) : visualisation cinématique 3D vibe-codée en Three.js de près d'un an de relevés — vol « 4 dimensions » au-dessus des plages de Nouméa (espace + temps), anneaux de qualité par zone, barres par point de prélèvement, timeline des ouvertures/fermetures de baignade ; interactive (souris, tactile, manette), pensée pour un écran de surf shop. Code : https://github.com/adriens/edb-noumea-threejs — démo : https://adriens.github.io/edb-noumea-threejs/ — article : https://dev.to/adriens/i-created-an-cinematic-data-driven-artwork-from-ocean-pollution-w-threejs-3882 — vidéo : https://youtu.be/-IE4Tg2EMvw
- Pistes ML révélées par la visualisation : corrélations de pollution entre plages, et prévision de la qualité de l'eau par site à partir de l'historique des pluies (données à demander à data.gouv.nc)
- Suite donnée à la clôture : demande d'ouverture officielle du jeu de données soumise le 22/12/2026 via la démarche des Ambassadeurs Open Data NC, l'écosystème edb-noumea (SDK, historique, MCP, Three.js) servant de cas d'usage concrets — de la donnée collectée par un citoyen vers l'open data institutionnel
- HuggingFace MCP Space : rastadidi/edb-noumea — serveur MCP pour accès direct aux données de qualité des eaux depuis les agents IA
- Écosystème complet : PyPI + Kaggle + GitHub Actions + TUI Go
- Exemple de data citizen appliqué au quotidien
- Genèse documentée dans une série LinkedIn Pulse 2019 : API REST → SVG badges → Twitter bot → AR → smart city (5 articles)
- Saga documentée : playlist YouTube dédiée (9 vidéos), articles Dev.to, composants multiples (SDK PyPI, TUI Go, repo de données, MCP Space, Three.js)

*Type : open-source*

**Tags :** [api-fication](../tags/api-fication.md), [civic-tech](../tags/civic-tech.md), [data](../tags/data.md), [devrel](../tags/devrel.md), [frugal](../tags/frugal.md), [go](../tags/go.md), [maintainer](../tags/maintainer.md), [nouvelle-caledonie](../tags/nouvelle-caledonie.md), [open-data](../tags/open-data.md), [open-source](../tags/open-source.md), [pacifique](../tags/pacifique.md), [python](../tags/python.md), [saga](../tags/saga.md), [scraping](../tags/scraping.md)
