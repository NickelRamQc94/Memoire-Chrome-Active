# Référence rapide — mémoire active et dynamique

**Statut :** proposition d’architecture, pas comportement déjà déployé. Les points implémentés aujourd’hui sont explicitement séparés ci-dessous.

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

## 3. Procédure de récupération

```text
Entrée : requête q, budget de contexte B tokens, instant t
1. Normaliser q; produire termes et représentation sémantique.
2. Retrouver les candidats exacts, puis lexicaux et sémantiques via des index séparés.
3. Dédupliquer par identifiant/version; garder source, commit, date et statut.
4. Calculer L, F, I, P, C et S pour chaque candidat.
5. Signaler les contradictions et valeurs périmées; ne pas les moyenner silencieusement.
6. Trier par S, puis sélectionner sous contrainte Σ tokens(i) ≤ B,
   en maintenant une diversité minimale des sources et des sujets.
7. Retourner les éléments avec provenance et statut; écrire une nouvelle note
   seulement après validation, sans écraser l’historique.
```

Cette sélection est une heuristique sous budget, pas une garantie d’optimalité. Pour réduire le coût, utiliser d’abord un filtre lexical/exact peu coûteux, calculer les caractéristiques sémantiques seulement sur les meilleurs candidats, et invalider le cache quand l’empreinte de l’index ou la version de configuration change.

## 4. Mesures pour régler les paramètres

Conserver un jeu de requêtes et réponses attendues, puis comparer les versions avec `precision@k`, `recall@k`, taux de source/commit manquant, taux de contradiction non signalée, fraîcheur, coût en tokens et latence p50/p95. Ajuster les poids sur un jeu de validation séparé; geler les valeurs choisies avant l’évaluation finale. Un résultat classé haut n’est pas automatiquement un fait vérifié.

## 5. Contrats indispensables

Chaque souvenir doit avoir un identifiant stable, une source, une date d’observation, un statut épistémique, une version/empreinte, une période de validité si nécessaire et le schéma d’unité pour chaque grandeur. `Vérifié`, `Fourni`, `Hypothèse`, `À vérifier`, `Contredit`, `Périmé` doivent rester distincts.

Voir `CONTRATS-DONNEES-MATHEMATIQUES.md` pour les constantes, variables, unités, booléens et invariants logiciels à contrôler.