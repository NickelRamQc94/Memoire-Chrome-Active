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

## 8. Familles mathématiques utiles à la mémoire

Ces familles sont des outils possibles, pas des lois à appliquer toutes au score de rappel.

### Fibonacci — expansion contrôlée

\[
F_0=0,\quad F_1=1,\quad F_n=F_{n-1}+F_{n-2}.
\]

Les tailles `1,2,3,5,8,…` peuvent ouvrir graduellement le nombre de candidats ou l’intervalle entre révisions. Ajouter une limite et mesurer le rappel/la latence; la suite ne prouve pas qu’un échéancier Fibonacci est optimal.

### Bernoulli — événement binaire et probabilité

Un feedback `x∈{0,1}` est une observation binaire; avec un prior `Beta(a,b)`, la moyenne après `s` succès et `f` échecs est `(a+s)/(a+b+s+f)`. Conserver l’incertitude et le sens exact de « succès ». L’utilité déclarée d’un résultat n’est pas sa véracité.

L’équation de Bernoulli des fluides `p+ρv²/2+ρgh=constante` est dimensionnellement homogène en pression (Pa), sous les hypothèses d’écoulement stationnaire, incompressible et non visqueux le long d’une ligne de courant. Les nombres de Bernoulli `Bₙ` proviennent de `x/(eˣ−1)=ΣBₙxⁿ/n!`; ils concernent les sommes et développements analytiques. Ces deux objets appartiennent à la connaissance de domaine et non au score mémoire générique.

### Kaluza–Klein — métrique et dimensions

Une écriture courante est `ds²=g_μν dx^μ dx^ν + φ²(dy+κA_μdx^μ)²`. Toute utilisation doit enregistrer signature, dimension, conventions, unités des coordonnées et hypothèses. Le fait qu’une formule apparaisse dans une note de projet ne valide pas une géométrie physique du système ACM.

### Précision décimale

Si l’utilisateur demande 25 chiffres après la virgule, utiliser des décimaux/rationnels exacts lorsque possible, une précision interne avec chiffres de garde et un arrondi d’affichage documenté (par défaut proposé : `ROUND_HALF_EVEN`). Entrer un décimal depuis sa chaîne, pas depuis un `float`. Garder séparés : précision numérique, précision de mesure et précision d’affichage. Pour les opérations courantes de recherche/rang, ne pas payer le coût de 25 décimales sans gain démontré.

## 9. NIKL — garde-fous de charge et d’inférence

Traiter `Non Intrusive Knowledge’s Load` comme le nom d’un objectif logiciel fourni par le propriétaire. Toute mesure de charge doit indiquer son proxy et sa limite : longueur/token-budget et répétition sont mesurables; la charge cognitive réelle exige un retour utilisateur et ne peut pas être déduite des tokens seuls.

Pour chaque lien inter-domaines proposé, conserver au minimum :

```text
source_A, source_B, type_de_lien, justification, statut,
unités/échelles, prédiction_testable, résultat_de_validation
```

Invariants NIKL à tester :

1. Aucun lien n’est promu au rang de fait sans source et statut explicites.
2. Les rapprochements incertains sont marqués `hypothesis`; les désaccords restent visibles.
3. La réponse respecte le budget de contexte et supprime les répétitions non utiles.
4. Une expansion s’arrête quand son gain prédictif marginal ne compense plus son coût.
5. La persistance ou l’usage de contexte sensible respecte le contrôle et le périmètre accordés par l’utilisateur.
6. Les scores de charge/intrusion restent des indicateurs de conception jusqu’à leur calibration par des tâches et retours mesurés.