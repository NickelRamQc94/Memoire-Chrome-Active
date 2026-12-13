# Référence rapide — mémoire active et dynamique

**Statut :** proposition d’architecture, pas comportement déjà déployé. Les points implémentés aujourd’hui sont explicitement séparés ci-dessous.

## 0. Principe NIKL — Non Intrusive Knowledge’s Load

**NIKL est ici le principe de conception nommé par le propriétaire**, pas un résultat établi ni une mesure clinique. Son objectif logiciel : fournir le minimum de connaissances nécessaire pour améliorer une prédiction ou une réponse, sans imposer des associations inutiles ni masquer leurs incertitudes.

Pour un ensemble de souvenirs `A` et une requête `q`, définir des mesures normalisées dans `[0,1]` :

- `G(A|q)` : gain prédictif mesuré contre une référence sans mémoire;
- `R(A|q)` : pertinence pour la requête;
- `C(A|q)` : couverture complémentaire des aspects nécessaires;
- `K(A|q)` : charge de connaissance, dont les tokens/contextes présentés;
- `I(A|q)` : intrusion (contenu non demandé, interruption ou usage de contexte sensible non nécessaire);
- `D(A)` : redondance entre souvenirs.

Une fonction de sélection candidate :

\[
J(A|q)=w_G G+w_R R+w_C C-w_K K-w_I I-w_D D,
\quad w_j\ge0.
\]

Tous les termes doivent être normalisés avant pondération; les poids sont des paramètres à apprendre/valider, pas des constantes. Le critère NIKL est de **minimiser charge et intrusion sous contrainte d’utilité** :

\[
A^*=\arg\min_A\bigl(w_KK+w_II+w_DD\bigr)
\quad\text{sous}\quad
G(A|q)\ge G_{\min},\; R(A|q)\ge R_{\min},\; tokens(A)\le B.
\]

Si aucun ensemble ne satisfait les contraintes, répondre avec ce qui est établi, signaler le manque et demander une précision plutôt que remplir l’espace par des rapprochements fragiles. Un « lien de concepts » doit apporter un gain prédictif mesurable ou rester explicitement une hypothèse.

Une passerelle entre deux concepts `a,b` peut être classée par :

\[
L(a,b|q)=v_S S+v_C C_a+v_P P+v_N N-v_X X-v_U U,
\]

où `S` mesure la similarité de structure, `C_a` la compatibilité causale, `P` le gain prédictif validé, `N` la nouveauté, `X` les contradictions et `U` l’absence de preuve/source. Les composantes doivent être calibrées et chaque arête garder ses sources. La proximité de mots seule n’est pas une liaison suffisante.

**Garde-fou :** `K` est un proxy logiciel (tokens, longueur, répétition), pas une mesure directe de la charge cognitive humaine. Ajuster le mode proactif à la demande explicite de l’utilisateur, conserver le contrôle sur la mémoire persistante et permettre d’inspecter/corriger les souvenirs.

**Exemple tiré du PDF fourni :** les notions de résistance osseuse, force, pression au sol, cinétique, tension et stratégie peuvent former un graphe de concepts. Une chaîne physique à tester serait `force → pression (F/A) → charge d’appui → stabilité`; « Ancre et Marteau » reste une description tactique tant qu’aucune mesure ne relie ces rôles aux vecteurs, au temps et au déplacement. La capture formule des questions, mais ne donne pas les données nécessaires pour calculer ces valeurs. Le modèle doit donc présenter le pont comme hypothèse, puis demander ou retrouver des mesures.

## 1. Ce qui existe dans le code examiné

`acm_bridge.py` construit localement un index d’URL avec postings lexicaux, utilise un classement BM25-like et ajoute des bonus exact/prefixe/domaine. `acm_moexiz_retroact.py` extrait et déduplique les URL, calcule des poids heuristiques à partir de mots-clés, sauvegarde un SHA-256 et compare deux ensembles de liens. Ces mécanismes classent des sources; ils ne mesurent pas la vérité, la qualité scientifique ou l’utilité personnelle d’un souvenir.

Pour le classement lexical actuel :

\[
IDF(t)=\ln\!\left(1+\frac{N-df(t)+0.5}{df(t)+0.5}\right),\quad
S_{lex}(q,d)=\sum_{t\in unique(q)} IDF(t)\frac{2.2tf(t,d)}{tf(t,d)+1.2}.
\]

Les coefficients `2.2`, `1.2` et les bonus `1000/100/50` sont des choix de code. Il faut les traiter comme paramètres versionnés, pas comme vérités universelles.

## 2. Modèle de score proposé

Normaliser chaque composante dans `[0,1]` avant de combiner :

- `L_i` : pertinence lexicale/sémantique de l’élément `i` pour la requête;
- `F_i` : fraîcheur temporelle;
- `I_i` : importance explicitement donnée ou fréquence d’usage;
- `P_i` : qualité de provenance/vérifiabilité (pas une probabilité de vérité);
- `C_i` : cohérence de contexte et de projet.

Pour des poids `w_j ≥ 0` et `Σw_j=1` :

\[
S_i=w_L L_i+w_F F_i+w_I I_i+w_P P_i+w_C C_i,\qquad 0\le S_i\le1.
\]

Fraîcheur à demi-vie `h_i>0` :

\[
F_i(\Delta t)=2^{-\Delta t/h_i},\qquad \Delta t=t_{now}-t_{source}.
\]

`Δt` et `h_i` doivent avoir la même unité de temps. N’appliquer une décroissance qu’aux notes périssables; une définition stable ou un fait historique ne doit pas devenir faux simplement parce qu’il vieillit. La révision explicite et la date de validité priment sur un score de récence.

Pour renforcer un signal d’usage sans dépasser 1, proposition :

\[
I_i^{new}=\min(1, I_i^{old}e^{-\lambda\Delta t}+\eta n_i),
\]

où `λ` a l’unité `1/temps`, `η` est un pas borné et `n_i` le nombre d’usages validés durant l’intervalle. Ne pas augmenter la confiance épistémique parce qu’une note est souvent consultée.

Aucun poids, demi-vie ou seuil universel n’est fixé ici : les calibrer à partir de tâches réelles et les enregistrer dans une configuration versionnée.

## 3. Expansion, fragmentation et complémentarité

### Expansion bornée

L’expansion produit des variantes de requête (synonymes, sigles, traductions, noms de projet) sans laisser le nombre de candidats exploser :

\[
C_0=\{q\},\qquad C_{k+1}=\operatorname{dedup}\big(C_k\cup T(C_k)\big),
\]

avec `|C_k| ≤ M`, un budget de tokens `B` et un arrêt quand le gain de rappel marginal devient inférieur à `δ`. `T` doit conserver la provenance de chaque variante. Le principe d’expansion/prolifération est donc une stratégie de recherche contrôlée, pas une multiplication sans limite.

La suite de Fibonacci peut fournir une **échelle de lots** d’expansion ou de révision : `1, 2, 3, 5, 8, 13, …`, définie par `F₀=0`, `F₁=1`, `Fₙ=Fₙ₋₁+Fₙ₋₂`. S’arrêter au premier palier qui satisfait le budget ou la couverture. Ne pas attribuer automatiquement un poids Fibonacci aux souvenirs : l’avantage doit être mesuré contre une recherche fixe et une recherche géométrique.

### Fragmentation avec chaîne de provenance

Chaque fragment garde `parent_id`, `fragment_id`, offsets source `[début, fin)`, empreinte, version, unité linguistique, et liens vers les fragments voisins. Une chaîne possible est :

```text
source → normalisation → fragmentation → typage/extraction → indexation
       → récupération → classement → synthèse → validation
```

Invariants : l’ensemble des fragments doit couvrir la source sans perte silencieuse; chaque transformation doit être retraçable; les fragments qui se chevauchent doivent être dédupliqués à la restitution; une synthèse doit pointer vers ses fragments sources. Adapter les frontières à la structure (phrase, paragraphe, code, équation), pas seulement à une longueur fixe.

### Complémentarité sans double compte

Pour un ensemble de résultats `A`, on peut mesurer `Coverage(A)` des aspects requis et `Redundancy(A)` par similarité entre résultats. Maximiser une utilité bornée :

\[
U(A)=\sum_{i\in A}S_i+\mu\,Coverage(A)-\lambda\,Redundancy(A),
\quad \sum_{i\in A}tokens_i\le B.
\]

Les termes `μ`, `λ` et les aspects requis sont à calibrer. Une « bonification » doit rester plafonnée, reliée à une source distincte et ne jamais transformer une répétition en preuve. Les contradictions se présentent côte à côte avec leurs provenances; elles ne s’annulent pas par moyenne.

## 4. Bernoulli, Kaluza–Klein et précision décimale

### Bernoulli — feedback binaire de récupération

Pour chaque recherche évaluée par l’utilisateur, définir `x∈{0,1}` (0 = résultat non utile, 1 = utile selon le critère annoncé). Ce retour mesure l’utilité perçue, **pas la vérité du contenu**. Avec un prior Beta `(a,b)`, après `s` succès et `f` échecs :

\[
\hat p=\mathbb E[p\mid data]=\frac{a+s}{a+b+s+f}.
\]

Estimer séparément par classe de requête ou stratégie et conserver l’incertitude; ne pas optimiser sur un seul feedback.

Deux autres objets Bernoulli sont à cataloguer selon le domaine du document, sans les confondre avec ce feedback :

- **Équation des fluides**, pour écoulement stationnaire, incompressible et sans viscosité le long d’une ligne de courant : `p + ρv²/2 + ρgh = constante` (chaque terme a l’unité Pa). À utiliser pour indexer ou vérifier des documents de physique, pas comme analogie non dimensionnée de la mémoire.
- **Nombres de Bernoulli**, définis par `x/(eˣ−1)=Σ Bₙ xⁿ/n!` au voisinage de zéro; utiles dans des identités de sommes et des développements numériques, rarement au classement de souvenirs.

### Kaluza–Klein — contenu scientifique typé

Une métrique de type Kaluza–Klein peut s’écrire, selon une convention courante,

\[
ds^2=g_{\mu\nu}dx^\mu dx^\nu+\phi^2(dy+\kappa A_\mu dx^\mu)^2.
\]

La forme dépend des conventions, de la signature et des dimensions des coordonnées/champs. Dans la mémoire, conserver l’équation, les hypothèses, les unités et la source comme contenu théorique; ne pas la traiter comme une structure géométrique effectivement mesurée du système de mémoire.

### Calcul décimal à 25 chiffres après la virgule

Pour les calculs qui le demandent (augmentation **ou** réduction), conserver les entrées en décimal exact, calculer avec une précision interne supérieure, puis arrondir uniquement à l’affichage. Convention proposée : 25 chiffres après la virgule, arrondi `half-even`; publier aussi la précision de calcul et la provenance des entrées. Ne pas construire `Decimal` depuis un float binaire.

```python
from decimal import Decimal, ROUND_HALF_EVEN, localcontext

def afficher_25_decimales(texte_a: str, texte_b: str, operation: str) -> str:
    a, b = Decimal(texte_a), Decimal(texte_b)
    with localcontext() as ctx:
        integer_digits = max(1, a.adjusted() + 1 if a else 1, b.adjusted() + 1 if b else 1)
        ctx.prec = max(50, len(a.as_tuple().digits), len(b.as_tuple().digits), integer_digits + 35)
        if operation == "addition":
            resultat = a + b
        elif operation == "soustraction":
            resultat = a - b
        else:
            raise ValueError("operation doit être 'addition' ou 'soustraction'")
        return format(resultat.quantize(Decimal("1e-25"), rounding=ROUND_HALF_EVEN), "f")
```

Ce petit exemple ne couvre que l’addition et la soustraction; multiplier/diviser doit avoir ses propres contrôles de division par zéro et de plage. Les fonctions transcendantes nécessitent une bibliothèque à précision arbitraire. **25 décimales d’affichage ne signifient pas 25 décimales de précision réelle.** Pour le classement courant, une précision décimale aussi élevée coûte du temps sans bénéfice mesuré : réserver ce mode aux réponses ou calculs explicitement concernés.

Exemple attendu : `0.1 + 0.2 → 0.3000000000000000000000000` (25 chiffres après la virgule).

## 5. Procédure de récupération

```text
Entrée : requête q, budget de contexte B tokens, instant t
1. Charger la référence prédictive sans mémoire calibrée hors ligne et l’objectif demandé.
2. Retrouver les candidats exacts, puis lexicaux et sémantiques via des index séparés.
3. Dédupliquer par identifiant/version; garder source, commit, date et statut.
4. Générer des liaisons candidates par structure/causalité, pas seulement par mots proches.
5. Calculer les gains, coûts NIKL et les contradictions avec provenance.
6. Si le gain estimé est insuffisant, élargir requête/fragments sous les bornes M et B.
7. Signaler les contradictions et valeurs périmées; ne pas les moyenner silencieusement.
8. Choisir les résultats complémentaires, puis sélectionner sous contrainte Σ tokens(i) ≤ B,
   en maintenant une diversité minimale des sources et des sujets.
9. Retourner les éléments avec provenance et statut; écrire une nouvelle note
   seulement après validation, sans écraser l’historique.
10. Mesurer ensuite le gain prédictif et le coût réel; arrêter l’expansion quand
    le gain marginal est inférieur à son coût NIKL.
```

Cette sélection est une heuristique sous budget, pas une garantie d’optimalité. Pour réduire le coût, utiliser d’abord un filtre lexical/exact peu coûteux, calculer les caractéristiques sémantiques seulement sur les meilleurs candidats, et invalider le cache quand l’empreinte de l’index ou la version de configuration change.

## 6. Mesures pour régler les paramètres

Conserver un jeu de requêtes et réponses attendues, puis comparer les versions avec `precision@k`, `recall@k`, gain prédictif face à la référence sans mémoire, taux de source/commit manquant, taux de contradiction non signalée, fraîcheur, coût en tokens et latence p50/p95. Mesurer aussi les retours « utile / superflu / trop intrusif » sans les interpréter comme des votes de vérité. Ajuster les poids sur un jeu de validation séparé; geler les valeurs choisies avant l’évaluation finale. Un résultat classé haut n’est pas automatiquement un fait vérifié.

## 7. Contrats indispensables

Chaque souvenir doit avoir un identifiant stable, une source, une date d’observation, un statut épistémique, une version/empreinte, une période de validité si nécessaire et le schéma d’unité pour chaque grandeur. `Vérifié`, `Fourni`, `Hypothèse`, `À vérifier`, `Contredit`, `Périmé` doivent rester distincts.

Voir `CONTRATS-DONNEES-MATHEMATIQUES.md` pour les constantes, variables, unités, booléens et invariants logiciels à contrôler.