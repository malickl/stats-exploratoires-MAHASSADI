# CO2 : richesse, géographie ou énergie ?

**Équipe :** MAHASSADI Adou Malick · Statistiques exploratoires · 16-17 décembre 2026

**Jeu de données :** Émissions de CO₂ et énergie par pays, 1990–2024 ([fiche](catalogue/co2_energie/FICHE.md))

## Question

Qu'est-ce qui est lié aux émissions de CO2 par habitant d'un pays en 2022 ?
1. Les pays riches émettent-ils plus ?
2. Les émissions diffèrent-elles selon la région du monde ?
3. Les pays à électricité majoritairement bas carbone émettent-ils moins ?

## Jeu de données

Données Our World in Data (licence CC BY 4.0), une ligne = un pays pour une année. Sur 7 805 lignes, 162 pays ont été conservés après filtrage sur 2022 et suppression des valeurs manquantes.

## Reproduire l'analyse

```bash
git clone https://github.com/<pseudo>/stats-exploratoires-mahassadi.git
cd stats-exploratoires-mahassadi
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. Les pays riches émettent plus : Spearman ρ = 0,895, p < 0,001.
2. L'Europe a la médiane la plus haute (5,65 t par habitant) et l'Afrique la plus basse (0,51 t), hors Océanie (2 pays).
3. Les pays à électricité bas carbone émettent moins (2,27 t contre 3,39 t, p = 0,023), mais l'effet est faible (-0,21).

![CO2 par habitant en fonction du PIB par habitant](figures/pib_co2.png)

*Plus le PIB par habitant est élevé, plus les émissions de CO2 par habitant sont élevées (Spearman ρ = 0,895).*

## Limites

- Les tests montrent un lien ou une différence, mais pas ce qui le cause.
- Seule l'année 2022 a été étudiée, les résultats pourraient être différents sur d'autres années.

## Répartition du travail

Projet réalisé seul.

## Usage de l'IA

Claude (Anthropic), pour comprendre les notions, me guider dans les tests, écrire une partie du code et m'aider à rédiger les interprétations et le README.

## Sources

- Données : Our World in Data. *CO₂ and Greenhouse Gas Emissions dataset* et *Energy dataset*. https://github.com/owid/co2-data ; https://github.com/owid/energy-data. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : aucun