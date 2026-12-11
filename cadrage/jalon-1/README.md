# Jalon 1 — Problème, terrain et marché

**Projet** : Archives · **Groupe** : 3 · **Rendu** : 11/12/2026

Archives met en parallèle la façon dont plusieurs médias traitent une même actualité, pour que chacun voie comment l'information est construite.

---

## 1. Énoncé

> **Problème** — Les enseignants qui font de l'éducation aux médias doivent préparer à la main chaque comparaison, comme le montre une séance du CLEMI (2 h 30, extraits choisis à l'avance), et les solutions numériques livrent surtout une analyse toute faite. Un élève qui ne compare pas lui-même risque d'adopter un avis biaisé, formé par quelqu'un d'autre.

> **Solution** — Archives est une application web interactive où l'élève choisit un événement, voit juxtaposés les traitements qu'en font plusieurs médias et se fait son propre avis, d'abord en parcours guidé puis en exploration libre.

---

## 2. Preuves terrain

Dans une phase exploratoire menée avant le ciblage définitif de notre solution, nous avons réalisé 6 entretiens qualitatifs anonymisés (8 échanges en présentiel, 15 répondants au total, sans questionnaire à ce stade) : 1 enseignant en banlieue parisienne (39 ans), 2 mères d'élèves lycéens (scénariste, 54 ans ; comédienne, 53 ans) et 12 jeunes/étudiants de 17 à 25 ans (dont des étudiants à Sciences Po Paris, Nanterre et en école d'ingénieur). Ces entretiens testaient initialement l'idée d'un comparateur d'actualités grand public, et leurs résultats ont directement motivé notre pivot vers un outil conçu pour les enseignants en appui de leurs cours. D'une part, ils confirment les difficultés des jeunes face à l'information : enfermement dans les bulles algorithmiques des réseaux sociaux, jugement des médias par méfiance globale ou ressenti plutôt que par analyse du langage, des chiffres ou des sources, et rejet des formats longs ou anxiogènes. D'autre part, ils contredisent l'hypothèse d'un usage autonome réussi en B2C : un répondant souligne qu'en libre-service, les utilisateurs risquent de ne lire que les titres ou de soupçonner un biais dans la sélection/synthèse des articles. À l'inverse, l'enseignant interrogé a immédiatement validé l'usage en classe en jugeant l'outil « hyper intéressant d'un point de vue pédagogique » pour faire débattre ses élèves.

---

## 3. Carte des parties prenantes

![Carte des parties prenantes : les élèves et les enseignants subissent le problème, les établissements prescrivent, les subventions paient Archives, les établissements pourraient acheter une licence, les données ouvertes l'alimentent](./parties-prenantes.png)

Source modifiable : [parties-prenantes.svg](./parties-prenantes.svg). Le cœur de la solution est l'expérience pédagogique. Deux financements sont des hypothèses (cadres en pointillés) : les médias, dont on peut se passer plutôt que de biaiser l'expérience, qui vaut par sa comparaison sans arbitre ; et les labos et clients d'API, secondaires, à intégrer seulement s'ils ne dégradent pas l'expérience. Les subventions sont le financement le plus réaliste à court terme (trait plein). Les établissements (publics, privés, supérieur) pourraient payer une licence : c'est une piste (flèche en pointillé), pas encore testée en entretien.

---

## 4. Paysage concurrentiel

### Matrice de positionnement

```mermaid
quadrantChart
    title Qui fait comparer, et pour qui ?
    x-axis "Document statique, préparé à la main" --> "Outil interactif, automatique, actualité réelle"
    y-axis "Outil d'experts" --> "Pensé pour la classe"
    quadrant-1 "Notre place"
    quadrant-2 "Ressources pédagogiques"
    quadrant-3 "Données brutes, hors classe"
    quadrant-4 "Outils interactifs hors classe"
    Statu quo: [0.1, 0.7]
    "CLEMI et Canopé": [0.2, 0.85]
    Ground News: [0.6, 0.4]
    data.ina.fr: [0.5, 0.2]
    Media Cloud: [0.8, 0.12]
    GDELT: [0.9, 0.05]
    Archives: [0.85, 0.85]
```

**Pourquoi ces deux axes** :
- **Document statique, préparé à la main → outil interactif, automatique, actualité réelle** : c'est le cœur de la différence. Les ressources pédagogiques (CLEMI) font déjà comparer, mais sur des documents choisis et préparés à l'avance ; nous automatisons le regroupement et la mise côte à côte sur l'actualité réelle.
- **Outil d'experts → pensé pour la classe** : c'est notre cible. Un outil puissant mais réservé aux chercheurs ne sert pas une séance de classe.

### Alternatives

| Alternative | Type | Ce qu'elle fait | Limite pour notre cible |
|---|---|---|---|
| Statu quo : documents, vidéos, revue de presse imprimée | À la main | L'enseignant prépare et commente | Long à préparer ; l'élève reçoit l'analyse |
| Ressources du CLEMI et de Réseau Canopé | Ressources pédagogiques publiques | Fiches et séquences d'éducation aux médias, dont des comparaisons du traitement d'un même sujet (ex. CM1-CM2 : deux extraits vidéo de TF1, 2 h 30) | Documents à préparer et à animer, événements choisis à l'avance ; pas d'outil interactif sur l'actualité réelle (à confirmer) |
| [Ground News](https://ground.news/about) | Produit commercial | Regroupe les articles d'un même événement, affiche un score de biais par média ; offre pour les enseignants | L'analyse est livrée (score de biais) ; échelle politique nord-américaine ; payant |
| [data.ina.fr](https://data.ina.fr) | Données publiques | Statistiques sur 13 chaînes TV et 7 radios, dont les lieux cités | Audiovisuel seulement ; données, pas une activité de classe |
| [Media Cloud](https://www.mediacloud.org) | **Open source** | Analyse de la couverture médiatique à grande échelle | À vérifier : outil de chercheurs, pas conçu pour la classe |
| [GDELT](https://www.gdeltproject.org) | **Données ouvertes** | Événements médiatiques mondiaux | Brut ; couverture française lacunaire (constaté dans notre POC du 30/10/2026) |

Ground News consulté le 05/12/2026 ; séquences du CLEMI repérées le 09/12/2026 (dossier Semaine de la presse 2025). Les lignes marquées « à confirmer » ou « à vérifier » restent à confirmer avant la soutenance.

### Créer ou contribuer ?

**Créer l'expérience pédagogique**, car les ressources existantes (CLEMI) font comparer sur des documents préparés à la main, et les outils automatiques (Ground News) livrent une analyse : à notre connaissance, aucun ne met l'élève devant l'actualité réelle de la presse française de façon interactive (à confirmer).
**Réutiliser plutôt que refaire les données** : GDELT, data.ina.fr et les flux RSS publics, sous leurs licences.
**Contribuer** à Media Cloud si une brique s'y prête ; notre propre code est publié sous AGPL-3.0.

---

Suites du point d'étape du 09/12 : [notes et suggestions](./notes-reunion.md).

---

## Déclaration d'usage de l'IA

Outil : Claude (Anthropic), via Claude Code. Usages : reformulation de l'énoncé, structuration du paysage concurrentiel, design de la carte des parties prenantes, transcription des enregistrements d'entretiens et aide à leur synthèse.
L'IA n'a interrogé personne : les preuves terrain viennent de nos entretiens, relus par l'équipe, et les décisions sont celles du groupe.

---

## Contribution et regard critique

- [Borges Mathis](./borges-mathis-contribution-critique.md)
- [Husson Stan](./husson-stan-contribution-critique.md)
- [Alle Pierre](./alle-pierre-contribution-critique.md)
