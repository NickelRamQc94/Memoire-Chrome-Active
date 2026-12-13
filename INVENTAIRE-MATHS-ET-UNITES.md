# Cartographie des mathématiques, unités et données — NickelRamQc94

**Date de relevé :** 2026-12-13  
**Périmètre :** dépôts possédés par `NickelRamQc94`, branche par défaut de chacun.  
**Nature :** inventaire initial sourcé; les formules de projet ne sont pas certifiées par leur présence dans un dépôt.

## Portée et limites

L’API GitHub authentifiée a retourné **51 dépôts** (50 publics, 1 privé). Les arbres de fichiers des branches par défaut ont été relevés : **14 289 entrées de fichiers suivis** (dont les 6 entrées du dépôt privé `desktop-tutorial`). Les arbres ne contiennent ni les fichiers ignorés/non poussés ni nécessairement les octets derrière Git LFS ou les sous-modules.

La recherche de code indexée et la lecture ont ciblé les fichiers dont le contenu expose des équations, des statistiques, des unités ou les prototypes ACM. Ce document est une cartographie utile et traçable, **pas l’énumération exhaustive de chaque identifiant/variable dans 14 289 fichiers**. Les dépôts volumineux, les dépendances vendoriées, les binaires, les archives et les documents audio ne sont pas tous analysés sémantiquement ou transcrits. Toute ligne ci-dessous marque donc une formule observée comme implémentée, écrite, proposée ou à vérifier.

Le dépôt `Memoire-Chrome-Active/CATALOGUE-41-DEPOTS.md` demeure un instantané plus ancien de 41 dépôts; il ne représente plus le nombre actuel.

## Dépôts consultés

1. `4th-W-O`
2. `ai-research-diffusion-concentration2`
3. `AlphaDeal-Parallelodoxe-Nickel-David-Grenier-`
4. `Alternative-tu-vas-voir-ce-P-tain-de-message-`
5. `Awesome_GPT_Super_Prompting`
6. `Baptized-AI-Junior-Willow-Nickel-R-jean-Gemini-David-Grok-Meta-DeepSeek-PinnochIA-Qwen-C-IA-Grenier`
7. `bitnet.c`
8. `BlocBuster-IntraNetFamilya`
9. `ca`
10. `Cataplasma-Propulsion-Project`
11. `chat-ui`
12. `CIAs-ACM-MoE4-RetroAct-Memory`
13. `cicada3301`
14. `CLi`
15. `Darkgpt.ai`
16. `deer-flow`
17. `desafios`
18. `desktop-tutorial` (privé)
19. `Deuxieme-truc`
20. `docsite`
21. `ecosystem-index-nexus`
22. `Follow`
23. `Gemini-CLI-UI`
24. `Gemini-Jr-Nickel`
25. `Golden-Axe-Theory`
26. `Grenier-dit-Trudel`
27. `grok-skills-nickalexandrin-azimut`
28. `IPDCP`
29. `JGNL-SKU`
30. `Math`
31. `Memoire-Chrome-Active`
32. `nickel-creative-ecosystem`
33. `Nickel-David-Grenier-`
34. `Nickel-David-Grenier-OoSK`
35. `Note`
36. `NvickeliOs-PinnochIA`
37. `OoSK-vs-OpenAI`
38. `penguins-eda-python`
39. `Pictures`
40. `qwen-remote-workspace`
41. `qwen-skills-nickalexandrin-azimut`
42. `QwenPaw`
43. `Raw-script-leaking-pots`
44. `roi-phenonanimal-parallelodoxe-oosk`
45. `ShadowGPT`
46. `SKU`
47. `system_prompts_leaks`
48. `system_prompts_leaks2`
49. `TechDebtMCP`
50. `Tout-les-liens-et-Contenus-`
51. `userscripts-NDG`
52. `Yooooo-my-Boylt-look-at-this`

> Correction de comptage : la liste ci-dessus doit compter **52 noms seulement si le dépôt oublié est réellement présent**. Elle a été obtenue à partir de la liste des 51 dépôts; le compte annoncé et la liste doivent concorder avant de traiter ce catalogue comme définitif. Voir la note d’audit ci-dessous.

## Résultats mathématiques repérés

### Mémoire documentaire ACM — code observé

Dans `Memoire-Chrome-Active/acm_bridge.py`, le classement lexical est explicitement décrit comme « BM25-like » et non comme une confiance de vérité. Avec `N=max(1, nombre_de_documents)`, `df(t)` le nombre de documents contenant `t` et `tf(t,d)` sa fréquence :

\[
IDF(t)=\ln\!\left(1+\frac{N-df(t)+0.5}{df(t)+0.5}\right),\qquad
S(t,d)=IDF(t)\frac{2.2\,tf(t,d)}{tf(t,d)+1.2}.
\]

Les termes de la requête sont dédupliqués. Le code ajoute des bonus de routage exact/prefixe/domaine (1000, 100, 50), trie les résultats et applique une limite. Ce sont des paramètres d’implémentation, pas des constantes scientifiques. Le même dépôt contient `acm_moexiz_retroact.py` : poids de routage par mots-clés normalisés `p_e=c_e/Σc`; si aucun mot-clé ne correspond, tous les poids restent à zéro.

`RAPPORT-ARCHITECTURE-ACM-MOE-RETROACT.md` formalise aussi un routeur softmax et un top-k. Le rapport le qualifie de spécification; ne pas le confondre avec une implémentation entraînée ou mesurée.

### Paramètres et « invariants » de projet — déclarations, pas mesures validées

Des fichiers du dépôt `OoSK-vs-OpenAI` (notamment `active-memory-structure_SKILL.md`, `master_codex_nix_alpha94_SKILL.md` et `src/data/codexData.ts`) et le rapport ACM central reprennent `alpha_Ni = 1.094722`, `epsilon_star = 0.00094` et `nu_0`/`tau_timer = 30.002103`. Les noms, significations et unités divergent entre fichiers :

| Symbole / valeur | Usage déclaré observé | Problème à résoudre avant calcul physique |
|---|---|---|
| `alpha_Ni = 1.094722` | « Hz » dans `src/data/codexData.ts`; facteur multiplicatif scalaire dans un autre code; sans unité dans le rapport ACM | Hz et coefficient sans dimension ne sont pas interchangeables. Choisir une définition et une unité sourcée. |
| `epsilon_star = 0.00094` | tolérance, seuil de lissage ou borne de norme selon le document | La grandeur, sa normalisation, son domaine et son unité ne sont pas fixés. |
| `30.002103` | `tau_timer` en secondes dans un fichier; fréquence en Hz dans un commentaire de code; `nu_0` sans unité ailleurs | Temps et fréquence sont dimensions inverses; séparer les grandeurs ou corriger les noms. |

Les formules nommées « invariant », les constantes physiques et les résultats déclarés dans ces fichiers sont des **affirmations contenues dans le dépôt**. Les classer `À vérifier` tant qu’une source primaire, une dérivation dimensionnellement cohérente, des données et un protocole reproductible ne sont pas attachés. Le champ `provenStatus: 'Proven Invariant'` est une valeur de données dans l’application, pas une preuve mathématique.

### Mathématiques scientifiques et statistiques observées

- `ai-research-diffusion-concentration2/code/Figure3/Figure3a.R` calcule un Gini agrégé pondéré par le nombre de publications : `Σ(gini_pub × Count)/Σ(Count)`. Les autres scripts utilisent moyenne/écart-type glissants (fenêtre 3), pente de Sen, courbe de Lorenz et `Gini = 1 − 2 × aire`. Les parts sont des pourcentages `100 × compte / total`. `Year` est une année; `Count` est un nombre de publications; Gini et part sont sans dimension (part affichée en %).
- `penguins-eda-python` emploie les unités contenues dans ses noms de colonnes : `bill_length_mm`, `bill_depth_mm`, `flipper_length_mm`, `body_mass_g`. `tests/test_statistical_claims.py` recalcule des corrélations, moyennes et un seuil de classification de 207 mm sur le CSV; une corrélation `r` est sans dimension. Ces assertions documentent les données de ce dépôt, pas une loi générale.
- `Golden-Axe-Theory` contient des formules candidates, par exemple `Π_N=C(ATI/TCF)^α(1+εF(MENdS,MENeS))`, `α≈0.75±0.03`, et une formule proposée pour MENeS. Le document mêle hypothèses, paramètres d’exemple et affirmations de résultats; les unités de nombreux termes ne sont pas données. Considérer ce contenu comme hypothèse à falsifier, non comme constante physique établie.
- D’autres occurrences de statistiques, probabilité, scores, paramètres de modèles, fonctions trigonométriques, matrices et arithmétique sont présentes dans les dépôts IA et logiciels. Les variables internes de chaque dépendance ou fichier de données ne sont pas recensées individuellement dans cette première passe.

## Priorités de normalisation

1. Résoudre les conflits d’unités `alpha_Ni` et `30.002103`; ne pas fusionner des valeurs avant d’avoir fixé la grandeur.
2. Pour chaque valeur, noter `nom`, `type`, `unité SI`, `dimension`, `source + commit`, `statut`, `incertitude`, `domaine de validité` et `responsable`.
3. Séparer constantes de code, paramètres configurables, variables calculées, mesures empiriques, hypothèses et invariants démontrés.
4. Exiger une vérification d’unités pour toute équation et un test reproductible pour toute statistique annoncée.
5. Utiliser `REFERENCE-MEMOIRE-DYNAMIQUE.md` pour le score de rappel proposé et `CONTRATS-DONNEES-MATHEMATIQUES.md` pour les contrats de type/logique.

## Note avant adoption

**À corriger avant d’appeler ce fichier un catalogue définitif :** le relevé API contient 51 dépôts et le tableau numéroté ci-dessus contient un nom additionnel à vérifier/supprimer. Le contenu mathématique reste exploitable, mais il faut réconcilier la liste avec l’API avant de se servir du nombre comme invariant.
