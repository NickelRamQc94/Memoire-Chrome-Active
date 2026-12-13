# Contrats de données mathématiques et logiques

**But :** rendre les formules auditables, éviter les mélanges d’unités et séparer calcul, mesure, hypothèse et logique. Ce fichier définit une convention à appliquer; il ne certifie pas les valeurs déjà présentes dans les dépôts.

## 1. Catégories à distinguer

| Catégorie | Définition pratique | Exemple |
|---|---|---|
| Constante physique sourcée | Valeur stable avec définition officielle, unité, source et incertitude | `c` en m·s⁻¹, seulement si le code cite la définition utilisée |
| Constante/configuration logicielle | Valeur nommée fixée par une version du programme | `SCHEMA_VERSION = 1`, coefficients BM25 |
| Paramètre de modèle | Valeur réglable, entraînée ou calibrée | poids `w_i`, demi-vie `h_i`, seuil de décision |
| Variable d’entrée | Valeur fournie à une exécution | requête, horodatage, température |
| Variable calculée | Résultat dérivé des entrées | score, moyenne, corrélation |
| Mesure/donnée empirique | Valeur issue d’un jeu de données ou d’un instrument | masse en g, longueur en mm |
| Hypothèse/conjecture | Énoncé testable mais non établi | loi d’échelle candidate dans Golden-Axe-Theory |
| Invariant logiciel | Propriété qui doit rester vraie à chaque exécution | somme des poids égale à 1; budget tokens respecté |
| Invariant mathématique démontré | Énoncé avec définitions, hypothèses et preuve reproductible | ne pas le déduire d’un nom de champ ou d’un label UI |

Un identifiant appelé `constant`, `invariant` ou `proven` ne suffit jamais à établir sa catégorie scientifique.

## 2. Enregistrement minimal d’une grandeur

```yaml
id: tau_timer
value: null
numeric_type: decimal
unit: s
physical_dimension: time
kind: model_parameter
status: to_verify
source:
  repository: NickelRamQc94/OoSK-vs-OpenAI
  path: master_codex_nix_alpha94_SKILL.md
  commit: <sha>
valid_from: null
valid_until: null
uncertainty: null
notes: Ne pas confondre avec une fréquence en Hz.
```

Remplacer `null` et `<sha>` seulement à partir d’une source réelle; ne pas inventer d’unité ou d’incertitude. Pour un nombre sans dimension, écrire explicitement `unit: 1` et indiquer la normalisation. Stocker les valeurs décimales sans les arrondir dans le calcul; arrondir seulement à l’affichage.

## 3. Règles d’analyse dimensionnelle

- Addition/soustraction : les deux opérandes doivent avoir la même dimension et unité compatible.
- Comparaison à un seuil : valeur et seuil doivent partager la dimension et le domaine de validité.
- Produit/quotient : composer les unités; une quantité comme `kg·m²·s⁻²` ne devient pas sans dimension sans normalisation explicite.
- `exp(x)`, `log(x)` et les fonctions trigonométriques exigent un argument sans dimension (ou une convention documentée).
- Une dérivée `dx/dt` a la dimension de `x` divisée par le temps; un paramètre dans `exp(-λt)` doit avoir l’unité inverse du temps.
- Une somme pondérée exige des composantes normalisées sur la même échelle et des poids sans dimension dont la somme est 1.

## 4. Logique et états manquants

Un booléen représente seulement `true` ou `false`. L’absence d’information n’est pas `false` : utiliser un état explicite `unknown`/`not_observed`, ou une valeur nullable documentée. Ne pas convertir silencieusement une erreur, une donnée manquante ou un calcul non fini en succès.

Pour les statuts épistémiques, préférer une énumération stable : `verified`, `owner_reported`, `hypothesis`, `to_verify`, `contradicted`, `stale`, `unavailable`. Un système peut conclure `unknown`; il ne doit pas fabriquer de certitude.

## 5. Invariants logiciels utiles à tester

Pour le score proposé de `REFERENCE-MEMOIRE-DYNAMIQUE.md` :

1. `0 ≤ L,F,I,P,C,S ≤ 1` et tous les résultats sont finis (`not NaN`, `not ±∞`).
2. `w_j ≥ 0` et `Σw_j = 1` à une tolérance numérique documentée.
3. `h > 0`, `Δt ≥ 0`, et un souvenir non périssable n’est pas déclassé par la seule récence.
4. Les identifiants sont uniques; chaque résultat a une provenance résoluble et un statut.
5. `Σ tokens(selection) ≤ B`; une contradiction conserve les deux sources et leurs dates.
6. Un même commit, index, configuration et requête produit le même classement déterministe, sauf composant explicitement probabiliste.

## 6. Exemples de dimensions repérées dans les dépôts

- `penguins-eda-python`: longueurs en `mm`, masse en `g`; corrélation `r` sans dimension; seuil 207 mm. Les unités sont indiquées par les colonnes du dataset.
- `ai-research-diffusion-concentration2`: année (calendrier), comptes d’articles (nombre), Gini sans dimension, part en pourcentage. Ne pas additionner des pourcentages à des nombres bruts.
- Mémoire ACM: `Δt`/demi-vie sont des temps; scores lexicaux et poids de routage sont des rangs/coefficients sans dimension, jamais des probabilités de vérité.
- `alpha_Ni`, `epsilon_star` et `30.002103` ont des annotations incompatibles ou incomplètes selon les fichiers. Les mettre en quarantaine des calculs physiques jusqu’à résolution documentée.

## 7. Cycle de vie conseillé

Pour toute nouvelle formule : enregistrer la formule symbolique, définir chaque variable et unité, vérifier les dimensions, préciser les conditions d’application, calculer sur des données versionnées, ajouter un test de référence et publier l’incertitude/les limites. Pour tout changement de paramètre : conserver l’ancienne valeur, la provenance, la date et l’effet mesuré sur les métriques.