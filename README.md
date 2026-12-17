# Ontologías

Interactive implementation of Ricardo José Dos Santos Guillén's doctoral thesis, "Estrategias basadas en la técnica de datos enlazados para la generación de conocimiento en ambientes inteligentes" (Universidad de Los Andes, Mérida, 2025). The page asks search engines not to index it.

- **Published at:** https://ld.agentic-amr.com (GitHub Pages, from the root of `main`).
- **Implementation only:** the thesis document is not part of this repository and must not be added.
- **Front end only:** plain HTML, CSS and ES modules, no build step and no dependencies. Page text is in Spanish.

## Scenes

| Hash | Part of the thesis | Engine |
|---|---|---|
| `#ciudad` | MiSCi with the linked data layer (3.1) | `assets/js/core/misci.js`, `assets/js/core/triples.js` |
| `#recomendador` | Hybrid recommender system (4) | `assets/js/core/hrs.js`, `assets/js/core/rm3.js` |
| `#aprendizaje` | Meta-learning architecture (5) | `assets/js/core/metalearning.js`, `assets/js/core/ml.js`, `assets/js/core/vae.js` |
| `#ontologias` | Ontology generator, AOGS (3.2) | `assets/js/core/aogs.js` |

## Commands

Run from the repository root:

```
npm start
npm test
```

## Data

- DBpedia diseases and symptoms, queried on 17 December 2026 (CC BY-SA).
- CODO v1.3 (CC BY 4.0), IDO-COVID-19 (CC BY 3.0), SAREF and SAREF4ENER (ETSI).
- Coffee, air quality and vital signs are simulated: the original data is not published. The page says so and shows the thesis value next to each measured one.
