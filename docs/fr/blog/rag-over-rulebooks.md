---
title: Questions-réponses augmentées par la recherche sur une collection bilingue de livres de jeu de rôle
description: Une étude chiffrée des configurations de recherche et d'agent pour répondre aux questions sur 107 livres de jeu de rôle sur table en français et en anglais, une collection bilingue mixte, avec des modèles hébergés et locaux.
keywords: RAG, génération augmentée par la recherche, BM25, SQLite FTS5, recherche dense, recherche hybride, reciprocal rank fusion, reranking, bge-reranker-v2-m3, Qwen3 Reranker, Qwen3 Embedding, recherche interlangue, expansion de requête, agents LLM, MCP, LLM-as-a-judge, modèles locaux, conversion PDF vers Markdown, évaluation
---

# Questions-réponses augmentées par la recherche sur une collection bilingue de livres de jeu de rôle

*Novembre 2026*

!!! abstract "Résumé"

    Nous avons construit et évalué un système de questions-réponses portant sur 107 livres de jeu de rôle sur table
    de deux gammes, en français et en anglais (8 045 pages, 4,5 millions de mots), convertis de PDF en Markdown avec
    des vérifications mot à mot. Chaque livre mêle règles, tableaux, blocs de statistiques, prose descriptive et
    images, comme bien des collections de documents. Les 378 questions de test portent sur les règles, les valeurs de
    tableaux, les faits d'univers, les réponses qui demandent deux passages, les réponses présentes seulement dans un
    livre de l'autre langue et les questions auxquelles les livres ne répondent pas. Un modèle a noté les réponses par
    rapport à des réponses de référence. Le reranker compte le plus : il fait passer la part des questions dont le
    passage figure dans les 5 premiers de 0,75 et 0,78 (recherche par mots-clés combinée à la recherche vectorielle)
    à 0,87 et 0,91. Avec Claude Haiku 5.5 qui répond à partir de 12 passages reclassés par bge-reranker-v2-m3 (bge),
    la configuration finale de l'étude, le mode recherche répond à 139 des 152 questions sur une gamme (140 lors
    d'une passe répétée) et à 206 des 226 sur l'autre. Un agent qui cherche lui-même dans les livres avec trois
    outils répond à 142 et 214, pour 8 à 11 fois plus de jetons. Des modèles de recherche Qwen3 plus grands ajoutent
    quelques réponses : Qwen3-Reranker-4B à la place de bge porte le mode recherche à 142 et 212, Qwen3-Embedding-4B
    avec ce reranker le porte à 142 et 214, et Qwen3-Embedding-4B avec Qwen3-Reranker-0.6B atteint 144 et 209 pour
    un temps de recherche proche de celui de la configuration finale. Aucun de ces gains n'est significatif par gamme
    (p de 0,077 à 0,61), et les deux qui figurent parmi les 14 tests principaux ne tiennent pas après
    correction de Holm. Sans les livres français, le mode recherche perd 23 des 152 réponses, et l'expansion de
    requête par dictionnaire en récupère environ la moitié ; elle n'aide que lorsque la bibliothèque ne contient aucun
    livre dans la langue de la question. Les meilleurs modèles locaux à poids ouverts arrivent à 3 à 5 réponses de
    Claude Haiku 5.5 en mode recherche (Inkling-2-Mini : 136 et 201), et LFM3-1.7B, avec 1,7 milliard de paramètres,
    répond à 124 et 169.

!!! tip "Principaux résultats en pratique"

    - **Faire passer les résultats de recherche par un reranker.** Lancer la recherche par mots-clés et la recherche
      vectorielle, fusionner les deux listes, puis noter à nouveau les 50 meilleurs avec un modèle reranker. C'est le
      plus fort gain apporté par un seul élément : le bon passage entre dans les 5 premiers pour 0,87 et 0,91 des
      questions, contre 0,75 et 0,78 sans lui.
    - **Préparer les livres.** Les découper aux titres, commencer chaque passage par son livre, son chemin de titres
      et sa page, et répéter la ligne d'en-tête dans chaque morceau d'un tableau (sur les 201 premières questions de
      la gamme B, répéter les en-têtes de tableau et compter comme trouvées les copies réimprimées ont supprimé 2 des 21
      échecs).
    - **Donner au modèle 12 passages de la gamme de la question.** Ne chercher que dans la gamme sur laquelle porte la
      question tient les passages de l'autre gamme à l'écart de ce que lit le modèle ; aucun de ces deux réglages ne
      fait varier les réponses au-delà du bruit.
    - **Garder les livres dans la langue des lecteurs.** Sans les livres français, 23 des 152 réponses ont été
      perdues ; traduire les termes de recherche avec un dictionnaire en a regagné environ la moitié.
    - **Un petit modèle hébergé suffit, et un modèle local s'en approche.** Claude Haiku 5.5 répond juste à environ
      91 % des questions sur les deux gammes ; en mode recherche, Inkling-2-Mini et Gemma 4, qui tiennent entièrement
      ou presque sur un seul GPU, sont à 3 à 5 réponses de lui (Gemma 4 n'a tourné que sur la gamme A). La plupart des
      erreurs restantes de Haiku 5.5 viennent de la recherche, pas du modèle.
    - **Le changement de reranker : Qwen3-Reranker-0.6B à la place de bge.** Il ne demande pas de nouveaux embeddings
      et ajoute environ 0,1 s de recherche par question. Il trouve plus de passages dans l'autre langue (rappel à 12 de
      0,87 sur les deux gammes, contre 0,83 et 0,82) et un peu moins de passages dans la même langue sur la gamme B ;
      il répond à 143 et 207, dans le bruit.
    - **L'option équilibrée : Qwen3-Embedding-4B avec Qwen3-Reranker-0.6B.** Elle donne le meilleur rappel à 12 sur
      la gamme A (0,949) et le meilleur nombre de réponses justes sur la gamme A (144), et 209 sur la gamme B, pour un
      temps de recherche proche de celui de bge. Elle coûte un modèle d'embedding de 4 Go et un recalcul des
      embeddings de la bibliothèque (27 minutes contre 7), et ajoute 1 et 2 réponses par rapport au changement de
      reranker, de façon non significative.
    - **L'option qualité : Qwen3-Embedding-4B avec Qwen3-Reranker-4B.** Elle donne le meilleur rappel à chaque seuil
      sur la gamme B et le meilleur nombre de réponses justes sur la gamme B (214 ; 142 sur la gamme A), pour environ
      4 fois le temps de recherche de bge. Le reranker 4B seul apporte l'essentiel de son gain à 5 passages, sans
      nouveaux embeddings. Aucun de ces trois choix n'apporte de gain significatif par rapport à la configuration
      finale ; les temps de recherche figurent en section 6.3.
    - **Un agent qui cherche lui-même dans les livres** répond à autant de questions que l'option qualité, pour 8 à
      11 fois plus de jetons.

## 1 Introduction

Un système de questions-réponses sur des documents réels doit traiter plus que du texte courant : des procédures
énoncées en prose, des valeurs contenues dans des tableaux, des faits dispersés dans de longues descriptions, des
corrections imprimées dans des volumes ultérieurs et des traductions qui ne couvrent qu'une partie de la collection.
Les livres de jeu de rôle sur table contiennent tout cela ; cette étude s'en sert donc comme banc d'essai. Ses méthodes
devraient se transposer à d'autres collections hétérogènes, comme des manuels ou des réglementations, qu'elle ne teste
pas.

Joueurs et meneurs de jeu posent deux sortes de questions à leurs livres : des questions de règles (« combien de dés
utilise un test de compétence ? ») et d'univers (« quelle langue parlent les habitants de cette région ? »). Un jeu
compte des dizaines de livres, et un groupe francophone possède souvent les livres de base en français et les
suppléments récents seulement en anglais.

Cette étude mesure la qualité des réponses de modèles de langage à de telles questions sur une telle collection, et la
configuration à recommander. Elle pose les questions suivantes :

1. Quelle est la contribution de chaque composant de recherche (recherche par mots-clés, recherche vectorielle, fusion,
   reranking) ?
2. Comment préparer le jeu de données (tableaux, copies, découpage, errata) pour que la recherche trouve la réponse ?
3. Que se passe-t-il quand la question et le livre qui y répond sont dans des langues différentes, et l'expansion de
   requête par dictionnaire aide-t-elle ?
4. Quand un agent qui cherche lui-même dans les livres fait-il mieux que le mode recherche, et à quel coût ?
5. Que valent les modèles locaux face aux modèles hébergés ?

Elle apporte un jeu bilingue de 378 questions avec leurs passages sources, des mesures appariées des composants de
recherche et des options du jeu de données confrontées au bruit mesuré de la génération et de la notation, une
comparaison de neuf modèles dans deux modes, et une analyse des échecs qui fonde la configuration recommandée.

Les livres sont protégés par le droit d'auteur : ce rapport ne nomme donc aucun jeu, livre ni terme propre au jeu, et
ne montre aucun texte de livre ni de question. Les deux gammes sont appelées gamme A (71 livres) et gamme B (36
livres) ; la section 3 décrit ce qui les distingue. Tous les exemples sont inventés.

!!! info "Termes utilisés dans ce rapport"

    - **Fragment** : un morceau d'un livre dans l'index, d'au plus 1 500 caractères environ. **Passage** : un
      fragment tel que la recherche le renvoie et que le modèle le lit.
    - **Mode recherche** : un programme de recherche choisit les passages et le modèle répond à partir d'eux. **Mode
      agent** : le modèle cherche et lit lui-même les livres, avec des outils.
    - La **recherche par mots-clés** (BM25) classe les passages selon les mots de la question, la **recherche
      vectorielle** selon leur sens, au moyen d'embeddings ; la **fusion des rangs** combine les deux listes.
    - **Reranker** (cross-encoder) : un modèle qui lit la question avec chaque passage candidat et note dans quelle
      mesure le passage y répond.
    - **Rappel à k** : la part des questions dont le passage source figure parmi les k premiers passages renvoyés.
    - **Gamme A, gamme B** : les deux gammes. **D1 à D4** : les quatre états de la bibliothèque et du jeu de
      questions (section 4.2).
    - **Réglages finaux** : périmètre de la gamme, les 50 meilleurs candidats fusionnés (la **réserve du
      reranker**) reclassés, 12 passages. **Configuration finale** : les réglages finaux avec les vecteurs de
      Qwen3-Embedding-0.6B et bge-reranker-v2-m3 (bge) : la configuration qu'utilise chaque comparaison. **Première
      configuration** : toute la bibliothèque, réserve de 30, 8 passages.
    - **Premières notes et notes à l'aveugle** : le premier jugement du correcteur, et un second rendu sans le nom
      du modèle qui a répondu (section 4.3).
    - **Dans le bruit** : pas plus grand que l'écart entre deux passes de la même configuration, 2 à 4 réponses
      par gamme (section 6.1). **p** : la probabilité d'un écart au moins aussi grand si les deux configurations
      étaient équivalentes ; en dessous de 0,05, un écart est dit significatif.
    - Deux nombres reliés par « et » se lisent gamme A puis gamme B, sauf mention contraire ; les comptes appariés se
      lisent « X gagnées, Y perdues » pour la configuration ou le modèle nommé en premier.

## 2 Travaux connexes

**Génération augmentée par la recherche.** Lewis et al. [1] conditionnent un générateur par des passages retrouvés, et
Gao et al. [2] passent en revue les chaînes de traitement qui ont suivi ; la nôtre est la configuration de base
« rechercher puis générer ».

**Recherche et reranking.** Nous combinons BM25 [3], via SQLite FTS5 [4], avec la recherche dense [5, 6] par fusion
réciproque des rangs [7], que Bruch et al. [8] comparent à la fusion par scores ; BEIR [9] a montré que BM25 est une
référence zero-shot solide. Un reranker cross-encoder [10] note ensuite à nouveau la liste fusionnée :
bge-reranker-v2-m3 [11] (bge ci-après), construit sur BGE M3 [12], ou les rerankers Qwen3, dont les modèles
d'embedding [13] fournissent nos vecteurs. Aucun modèle de recherche n'a été affiné sur ce corpus.

**Recherche interlangue.** MIRACL [14] et mMARCO [15] couvrent la recherche au sein de nombreuses langues ; notre cas
va d'une langue à l'autre, comme TREC NeuCLIR [16]. Notre expansion de requête suit l'approche par dictionnaire de
Ballesteros et Croft [17] ; les expansions générées par un modèle, comme HyDE [18] et Query2doc [19], n'ont pas été
testées.

**Questions et contexte.** Nos questions combinées suivent la conception multi-saut de HotpotQA [20], et nos questions
sans réponse reprennent les questions insolubles de SQuAD 2.0 [21]. Nous donnons peu de passages au modèle, car les
modèles exploitent moins bien le milieu d'un long contexte [22].

**Notation par un modèle.** Les modèles juges présentent des biais de position, de verbosité et d'autopréférence
[23, 24] et, sur des questions en domaine ouvert, ils s'accordent mieux avec les humains que ne le font les scores de
correspondance exacte et de recouvrement de jetons, bien qu'ils acceptent certaines longues réponses inventées [25].
RAGAS [26] et ARES [27] automatisent l'évaluation RAG sans réponses de référence. Nous notons par rapport à des
réponses de référence, et vérifions le correcteur à l'aveugle et avec un second modèle.

**Agents.** Notre agent suit ReAct [28], qui entrelace raisonnement et appels d'outils ; IRCoT [29] et Self-RAG [30]
sont d'autres façons d'itérer la recherche. Ses outils atteignent les modèles hébergés via le Model Context Protocol
(MCP) [31].

**Découpage et conversion.** Le contexte de fragment généré [32] et le découpage sémantique [33] sont des solutions de
rechange à nos fragments découpés par règles aux titres. Les analyseurs de PDF, comparés par OmniDocBench [34], comme
Nougat [35] et Docling [36], lisent l'image de la page ; notre conversion la lit aussi, mais prend chaque mot dans la
couche texte du PDF.

**Statistiques.** Nous donnons des intervalles de score de Wilson [37], testons les résultats appariés avec le test
exact de McNemar [38] comme le recommandent Dror et al. [39], et appliquons la procédure de Holm [40] aux tests sur
lesquels repose la recommandation. Smucker et al. [41] préfèrent les tests de randomisation pour les métriques de
recherche ; nous testons plutôt avec McNemar les correspondances complètes par question.

## 3 Corpus

Le corpus compte 107 livres répartis en quatre collections : deux gammes, chacune en français et en anglais
(tableau 1).

*Tableau 1. Taille du corpus par collection. Les pages sont les ancres de page du Markdown ; les fragments sont les
passages de l'index de recherche par défaut. Les mots dans les tableaux excluent les lignes de séparation.*

| Collection | Livres | Pages | Mots | Tableaux Markdown | Liens d'images | Fragments | Caractères par fragment (moyenne) | Mots dans les tableaux | Nombres pour 1 000 mots | Mots entre titres (médiane) |
|---|---|---|---|---|---|---|---|---|---|---|
| Gamme A, anglais | 58 | 2 983 | 1 583 275 | 2 613 | 1 635 | 10 844 | 895 | 9,0 % | 46,9 | 130 |
| Gamme A, français | 13 | 1 296 | 747 167 | 1 152 | 786 | 4 725 | 994 | 11,5 % | 41,8 | 155 |
| Gamme B, anglais | 18 | 225 | 100 659 | 57 | 110 | 648 | 960 | 2,5 % | 21,3 | 157 |
| Gamme B, français | 18 | 3 541 | 2 113 461 | 169 | 1 377 | 11 750 | 1 127 | 0,8 % | 14,3 | 238 |
| Total | 107 | 8 045 | 4 544 562 | 3 991 | 3 908 | 27 967 | environ 1 000 | s.o. | s.o. | s.o. |

Les deux gammes ont des profils linguistiques opposés. La gamme A est surtout anglaise : chacun de ses livres français
traduit un livre anglais que la bibliothèque contient aussi, et beaucoup de livres anglais (dont 33 courts suppléments)
n'ont pas de version française. La gamme B est surtout française : le livre de règles de base, les suppléments de
règles, les livres d'univers et les scénarios sont en français, et ses 18 livres anglais sont courts (225 pages en
tout), sans livre de règles de base. Outre les règles et les tableaux, les livres contiennent des blocs de
statistiques, des chapitres d'univers, des scénarios, des lettres et rapports écrits dans l'univers du jeu, des cartes,
des feuilles de personnage, des encadrés et des errata.

Les gammes présentent aussi leur contenu différemment, ce qui rend chacune difficile à interroger à sa manière :

- **La gamme A énonce ses règles avec des nombres**, dans de nombreux tableaux et de courtes sections (tableau 1).
  Beaucoup de réponses tiennent en une ligne de tableau, à laquelle un passage ne correspond que s'il porte l'en-tête
  et le sujet du tableau. Ses suppléments réimpriment des règles, si bien que beaucoup de passages ont des
  quasi-copies.
- **La gamme B énonce ses règles en prose**, avec peu de tableaux et de longues sections en français, si bien qu'une
  règle ou un fait d'univers se trouve souvent au milieu d'un long passage.

Avec la configuration finale, la recherche manque un passage nécessaire pour 6 des 104 questions de règles, de
valeurs et d'univers à passage unique de la gamme A, contre 3 des 157 de la gamme B ; sur les deux gammes, la plupart
des échecs portent sur les questions combinées et interlangues : 9 des 38 de la gamme A et 13 des 56 de la gamme B.

### 3.1 Conversion

Chaque livre est devenu un fichier Markdown. Des agents Claude ont écrit chaque page à partir de son image, en prenant
chaque mot dans la couche texte du PDF, et un script de vérification rejetait toute page dont les mots ou leur ordre
différaient de cette couche. Chaque livre est arrivé à zéro page en échec, hormis quelques pages dont la couche texte
ne contient qu'une partie des valeurs imprimées ; le taux d'erreur résiduel n'a pas été mesuré. Sous chaque titre, une
ligne de localisation donne le livre, le chemin de titres et la page ; les tableaux gardent leur ligne d'en-tête
imprimée ; et une référence comme « voir page N du livre de règles de base » devient un lien vers cette page. Les
errata des éditeurs sont appliqués directement dans le texte, le texte imprimé étant conservé dans une zone étiquetée ;
une correction imprimée dans un livre ultérieur reste un passage distinct qui concurrence la règle qu'elle corrige. Les
filigranes d'achat, qui portent les données personnelles de l'acheteur, sont supprimés.

Pour chaque gamme, une référence de traduction associe termes français et anglais (vocabulaire de règles, traits,
titres de livres) à la page qui définit chacun : environ 420 paires pour la gamme B, tirées de quatre textes français
comparés à leurs originaux anglais, et environ 2 750 pour la gamme A, tirées des 13 livres qui existent dans les deux
langues. Un relecteur a vérifié 60 entrées de la gamme A tirées au hasard en les confrontant aux deux livres : 59
étaient justes, et une page erronée a été corrigée.

## 4 Jeu de questions

Les 378 questions se répartissent en 152 sur la gamme A (104 en français, 48 en anglais) et 226 sur la gamme B (190 en
français, 36 en anglais), selon les types du tableau 2. Chacune a un type, une réponse attendue, un à cinq faits qu'une
réponse correcte doit énoncer, et ses passages sources, chacun donné par un fichier de livre, une ancre de page et une
citation exacte d'au plus 300 caractères. L'annexe C montre un enregistrement.

*Tableau 2. Questions par type et par gamme.*

| Type | Ce qu'il teste | Gamme A | Gamme B |
|---|---|---|---|
| Règle | une règle ou une mécanique énoncée dans un seul passage | 41 | 73 |
| Valeur | un nombre ou une entrée lu dans un tableau, un bloc de statistiques ou une liste | 41 | 44 |
| Univers | un fait de l'univers | 22 | 40 |
| Interlangue | le seul livre qui répond est dans une autre langue que celle de la question | 23 | 38 |
| Combinée | la réponse exige deux passages ou deux livres, comme une règle et sa correction ultérieure | 15 | 18 |
| Sans réponse | les livres ne répondent pas ; une réponse correcte le dit | 10 | 13 |
| Total | | 152 | 226 |

Les questions interlangues de la gamme B comptent 31 questions en français auxquelles seuls des livres anglais
répondent et 7 questions en anglais auxquelles seuls des livres français répondent. Les 66 premières questions de la
gamme A, les questions appariées, sont des questions en français dont la réponse figure à la fois dans un livre français
et dans son original anglais (toutes sauf une citent les deux comme sources) ; elles mesurent ce que perd une
bibliothèque privée des livres français.

### 4.1 Rédaction et vérification

Des agents Sonnet ont rédigé les questions, un agent par partie de la bibliothèque, formulées comme les poserait un
joueur ou un meneur de jeu ; la façon dont ils ont choisi les sujets dans chaque partie n'a pas été enregistrée. La
gamme B comptait d'abord 201 questions ; 25 questions en français portant sur les livres disponibles seulement en
anglais ont été ajoutées ensuite, pour couvrir le cas interlangue courant. Un agent Opus a vérifié chaque question
d'après les livres : la citation se trouve sous son ancre, elle étaye la réponse, et aucun autre passage ne répond
différemment. Un script a revérifié chaque citation et chaque ancre, et l'auteur a contrôlé un échantillon de la
gamme B.

### 4.2 États du jeu de données

Les analyses d'échecs ont révélé des défauts de questions, chacun corrigé avant les passes suivantes : 9 questions ont
été corrigées et 27 questions de la gamme B ont été modifiées pour nommer leur jeu. Avec ces corrections et
l'agrandissement de la bibliothèque, l'étude compte quatre états du jeu de données. D1 et D2 sont des états antérieurs
limités à la gamme B ; D3 ajoute la gamme A, et D4 contient les corrections. Chaque tableau indique son état. Quelques
comparaisons couvrent deux états et incluent donc les corrections de questions : la passe répétée du mode agent sur la
gamme B (section 6.1), l'écart antérieur du mode agent (6.4) et les modèles évalués avant et après la configuration
finale (6.8). La comparaison des modèles utilise l'état D3 (tableau 7) ; les passes de la configuration finale
utilisent l'état D4. D3 et D4 existent aussi sous forme d'une copie de la gamme A limitée à l'anglais, sans ses
13 livres français. L'annexe B liste les états et les corrections.

### 4.3 Notation

**Recherche.** Une source est trouvée quand les lignes de sa citation sont comprises dans les lignes fournies au modèle
(des plages adjacentes d'un même fichier s'additionnent), ou quand un passage fourni est une copie du fragment qui
contient la citation, car les livres réimpriment du texte. Une question obtient 1 quand toutes les sources d'un même
groupe sont trouvées ; une question combinée obtient la part de ses sources trouvées. Le rappel à k est le score moyen
dans les k premiers passages, sur les questions qui ont des sources (142 sur la gamme A, 213 sur la gamme B). Une
correspondance complète est plus stricte pour les questions combinées : toutes les parties dans les k premiers. Les
tests appariés sur la recherche utilisent les correspondances complètes.

**Réponses.** Claude Sonnet 5.5 note chaque réponse, sous forme d'agents qui traitent chacun un lot de 25 réponses d'une
même passe. Une réponse est correcte quand elle énonce tous les faits requis et que rien ne les contredit ; pour une
question sans réponse, quand elle dit que les livres ne traitent pas le sujet. Le correcteur lit l'enregistrement
complet de la question (réponse attendue, faits requis, citations et notes) et a pour consigne de juger d'après la
réponse attendue, les faits requis et les notes seulement. Le correcteur ne cherche pas dans les livres : il confronte
une réponse à un enregistrement qui dit quoi trouver, une tâche plus facile que de répondre. Munis d'une réponse de
référence, les modèles juges commettent moins d'erreurs de notation, comme l'a mesuré une étude sur des questions de
mathématiques [23], même s'ils acceptent encore certaines réponses fausses [25]. Chaque décompte de ce rapport est le
jugement d'un modèle, sauf la note d'une question : après que cette question de la gamme A a été modifiée pour accepter
l'une ou l'autre de deux valeurs imprimées (annexe B.1), sa note a été fixée à « correcte » à la main dans 7 passes en
D3.

**Contrôles du correcteur.** Lors de la première notation, les enregistrements lus par le correcteur portaient le nom
du modèle qui avait répondu. Deux contrôles bornent l'effet que ce nom, et la variation propre du correcteur, ont pu
avoir :

- *Nouvelle notation à l'aveugle.* Les 2 496 réponses de 20 passes (la comparaison des modèles, la configuration
  finale, les passes de la gamme B dans les deux modes et les passes de référence des plus grands modèles de recherche)
  ont été notées une seconde fois à partir du seul identifiant de la question et du seul texte de la réponse. Parmi ces
  notes, 26 ont changé (1,0 %, intervalle de Wilson à 95 % : 0,7 à 1,5 %), dans les deux sens : 7 réponses de Claude
  sont devenues fausses et 3 justes, et parmi les réponses des autres modèles, 8 sont devenues fausses et 8 justes.
  Aucune passe n'a varié de plus de 4 réponses, et l'ordre des modèles s'est maintenu. Comme cette nouvelle notation à
  la fois masquait le nom et notait une seconde fois, 1,0 % borne ensemble l'effet du nom et le bruit de répétition du
  correcteur. Les passes ultérieures n'ont été notées qu'à l'aveugle. Une comparaison utilise les notes à l'aveugle
  quand ses deux passes en disposent, et les premières notes sinon.
- *Second correcteur.* Claude Opus 5.5 a noté à nouveau six passes (672 réponses, dont celles de Sonnet). Les deux
  correcteurs ont divergé sur 7 réponses (1 %), chacune une réponse partielle ou prudente que Sonnet a acceptée et
  Opus non. Les réponses de Sonnet lui-même comptent 1 désaccord sur 184 et celles des autres modèles 6 sur 488
  (test exact de Fisher, p = 0,68).

L'accord entre deux correcteurs d'une même famille ne mesure pas l'erreur par rapport au jugement d'une personne : ils
peuvent partager des biais [23, 24].

## 5 Systèmes

Le système répond selon deux modes (figure 1).

*Figure 1. Mode recherche et mode agent. Les nombres de jetons sont donnés par question, avec Claude Haiku 5.5 dans la
configuration finale.*

<figure class="rkf" data-fig="pipeline" style="width:100%;max-width:560px;margin:1em auto"><svg viewBox="0 0 560 464" width="100%" role="img" aria-labelledby="rkf-pipeline-t rkf-pipeline-d">
<title id="rkf-pipeline-t">Comment une question reçoit sa réponse</title>
<desc id="rkf-pipeline-d">Deux schémas de flux. Mode recherche : la question part vers la recherche par mots-clés et la recherche vectorielle, leurs listes sont fusionnées, un reranker réévalue les 50 meilleurs candidats et le modèle de chat répond d'après les 12 meilleurs passages. Mode agent : le modèle de chat appelle trois outils (lister les livres, chercher un motif, lire des lignes) jusqu'à 20 fois, puis répond.</desc>
<style>.rkf{--rkf-a:#2a78d6;--rkf-b:#eb6834;--rkf-c:#1baf7a;--rkf-grid:rgba(0,0,0,.12)}[data-md-color-scheme="slate"] .rkf .seg.on-a{fill:#111}[data-md-color-scheme="slate"] .rkf{--rkf-a:#3987e5;--rkf-b:#d95926;--rkf-c:#199e70;--rkf-grid:rgba(255,255,255,.16)}.rkf text{fill:var(--md-default-fg-color);font-size:13px}.rkf .tick,.rkf .sub{font-size:12px;opacity:.75}.rkf .ttl{font-weight:600}.rkf .a{fill:var(--rkf-a)}.rkf .b{fill:var(--rkf-b)}.rkf .c{fill:var(--rkf-c)}.rkf .a,.rkf .b,.rkf .c{stroke:var(--md-default-bg-color);stroke-width:2}.rkf .g{stroke:var(--rkf-grid);stroke-width:1}.rkf .hit{fill:transparent}.rkf .ba{fill:var(--rkf-a);opacity:.13}.rkf .bb{fill:var(--rkf-b);opacity:.13}.rkf .box{fill:var(--md-default-fg-color--lightest);stroke:var(--md-default-fg-color--lighter);stroke-width:1}.rkf .arr{stroke:var(--md-default-fg-color);stroke-opacity:.5;stroke-width:1.5;fill:none}.rkf .ah{fill:var(--md-default-fg-color);fill-opacity:.5}.rkf .lnk{stroke:var(--md-default-fg-color);stroke-opacity:.3;stroke-width:2}.rkf .val{font-size:11px}.rkf .seg{fill:#111;font-size:12px}.rkf .seg.on-a{fill:#fff}.rkf .muted{opacity:.75;font-style:italic}</style>
<defs><marker id="rkf-pipeline-ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path class="ah" d="M0 0L10 5L0 10Z"/></marker></defs>
<text class="ttl" x="140" y="18" text-anchor="middle">Mode recherche</text>
<text class="ttl" x="420" y="18" text-anchor="middle">Mode agent</text>
<rect class="box" x="80" y="30" width="120" height="30" rx="6"/>
<text x="140.0" y="49.0" text-anchor="middle">Question</text>
<rect class="box" x="10" y="90" width="125" height="44" rx="6"/>
<text x="72.5" y="108.0" text-anchor="middle">Par mots-clés</text>
<text class="sub" x="72.5" y="124.0" text-anchor="middle">BM25, top 50</text>
<rect class="box" x="145" y="90" width="125" height="44" rx="6"/>
<text x="207.5" y="108.0" text-anchor="middle">Vectorielle</text>
<text class="sub" x="207.5" y="124.0" text-anchor="middle">embeddings, top 50</text>
<path class="arr" d="M120 60L72 88" marker-end="url(#rkf-pipeline-ah)"/>
<path class="arr" d="M160 60L208 88" marker-end="url(#rkf-pipeline-ah)"/>
<rect class="box" x="30" y="164" width="220" height="44" rx="6"/>
<text x="140.0" y="182.0" text-anchor="middle">Fusion des rangs</text>
<text class="sub" x="140.0" y="198.0" text-anchor="middle">une liste fusionnée</text>
<path class="arr" d="M72 134L110 162" marker-end="url(#rkf-pipeline-ah)"/>
<path class="arr" d="M208 134L170 162" marker-end="url(#rkf-pipeline-ah)"/>
<rect class="box" x="30" y="238" width="220" height="44" rx="6"/>
<text x="140.0" y="256.0" text-anchor="middle">Reranker</text>
<text class="sub" x="140.0" y="272.0" text-anchor="middle">réévalue les 50 meilleurs</text>
<path class="arr" d="M140 208L140 236" marker-end="url(#rkf-pipeline-ah)"/>
<rect class="box" x="30" y="312" width="220" height="44" rx="6"/>
<text x="140.0" y="330.0" text-anchor="middle">12 meilleurs passages</text>
<text class="sub" x="140.0" y="346.0" text-anchor="middle">avec livre et page</text>
<path class="arr" d="M140 282L140 310" marker-end="url(#rkf-pipeline-ah)"/>
<rect class="box" x="30" y="386" width="220" height="44" rx="6"/>
<text x="140.0" y="404.0" text-anchor="middle">Modèle de chat</text>
<text class="sub" x="140.0" y="420.0" text-anchor="middle">répond d'après eux, cite les pages</text>
<path class="arr" d="M140 356L140 384" marker-end="url(#rkf-pipeline-ah)"/>
<text class="sub" x="140" y="452" text-anchor="middle">environ 8 000 jetons par question</text>
<rect class="box" x="360" y="30" width="120" height="30" rx="6"/>
<text x="420.0" y="49.0" text-anchor="middle">Question</text>
<rect class="box" x="320" y="90" width="200" height="44" rx="6"/>
<text x="420.0" y="108.0" text-anchor="middle">Modèle de chat</text>
<text class="sub" x="420.0" y="124.0" text-anchor="middle">planifie, cherche, lit</text>
<path class="arr" d="M420 60L420 88" marker-end="url(#rkf-pipeline-ah)"/>
<rect class="box" x="320" y="190" width="200" height="80" rx="6"/>
<text x="420.0" y="210.0" text-anchor="middle">Trois outils</text>
<text class="sub" x="420.0" y="226.0" text-anchor="middle">lister les livres</text>
<text class="sub" x="420.0" y="242.0" text-anchor="middle">chercher un motif</text>
<text class="sub" x="420.0" y="258.0" text-anchor="middle">lire des lignes d'un livre</text>
<path class="arr" d="M400 134L400 188" marker-end="url(#rkf-pipeline-ah)"/>
<path class="arr" d="M440 190L440 136" marker-end="url(#rkf-pipeline-ah)"/>
<text class="sub" x="448" y="167">jusqu'à 20 appels</text>
<rect class="box" x="320" y="386" width="200" height="44" rx="6"/>
<text x="420.0" y="404.0" text-anchor="middle">Réponse</text>
<text class="sub" x="420.0" y="420.0" text-anchor="middle">avec citations</text>
<path class="arr" d="M520 112L545 112L545 408L522 408" marker-end="url(#rkf-pipeline-ah)"/>
<text class="sub" x="420" y="452" text-anchor="middle">60 000 à 85 000 jetons</text>
</svg></figure>

### 5.1 Mode recherche

L'index découpe chaque livre aux titres en fragments d'environ 1 500 caractères au plus, chacun commençant par sa ligne
de localisation. Un bloc plus long est coupé entre deux lignes, un morceau de tableau répète les lignes d'en-tête du
tableau, et un changement de page à l'intérieur d'un fragment apparaît sous forme de marqueur de page. L'index est une
seule base SQLite : les fragments, une table plein texte FTS5 et un vecteur float32 par texte de fragment distinct.
L'annexe C montre trois passages tels que le modèle les reçoit.

Une requête suit quatre étapes :

1. BM25 et la recherche vectorielle sur des vecteurs Qwen3-Embedding-0.6B renvoient chacun leurs 50 meilleurs
   candidats dans la gamme de la question.
2. La fusion réciproque des rangs (k = 60) combine les deux listes.
3. Un reranker cross-encoder note à nouveau les meilleurs candidats fusionnés par rapport à la question : 30 au
   départ, 50 dans la configuration finale.
4. Les k premiers passages (8 au départ, 12 dans la configuration finale) vont au modèle de chat, qui répond à partir
   d'eux seuls et cite le livre et la page.

Options mesurées une à une : l'expansion de requête avec la référence de traduction (`+expand` ajoute les termes de
l'autre langue à la requête par mots-clés, `+expand-all` aussi à la requête vectorielle ; le reranker voit toujours la
question d'origine), la suppression des passages quasi dupliqués, cinq règles de découpage, et le périmètre (la gamme
de la question ou toute la bibliothèque). L'annexe A donne les réglages exacts.

### 5.2 Mode agent

L'agent dispose de trois outils sur les livres de la gamme de la question : lister les livres (avec la langue et la
portée de chacun), chercher une expression régulière (jusqu'à 40 lignes correspondantes) et lire des lignes d'un
fichier (au plus 120 lignes et 20 000 caractères par appel). Son prompt système décrit la bibliothèque et une méthode :
lister les livres, chercher les termes clés et leurs variantes, lire autour des meilleurs résultats, et ne répondre
qu'à partir de ce qui a été lu, avec citations. Après 20 appels d'outils, il a droit à un dernier tour sans outils.

### 5.3 Backends

Les modèles hébergés, Claude Haiku 5.5 et Claude Sonnet 5.5, ont tourné via la ligne de commande Claude Code en mode
non interactif, isolés des réglages, des outils et de la mémoire de l'utilisateur. En mode agent, Claude Code exécute
la boucle d'outils, et ses seuls outils sont les trois outils du harnais, servis par MCP avec la même sortie que les
outils locaux. Les modèles locaux ont tourné sur llama.cpp [42] derrière un serveur compatible OpenAI, avec la boucle
d'outils propre au harnais (tableau ci-dessous).

*Modèles locaux, précision de leurs poids et emplacement des poids pendant les passes.*

| Modèle | Poids | Emplacement des poids |
|---|---|---|
| Qwen3.8 Flash Next | 4 bits | surtout en mémoire centrale |
| Mistral Small 4 119B | 4 bits | surtout en mémoire centrale |
| Qwen3.6 35B-A3B | 4 bits | GPU, presque entièrement |
| Inkling-2-Mini (26,4 milliards de paramètres, dont 3,4 milliards actifs) | 4 bits | GPU, presque entièrement |
| Gemma 4 26B-A4B | 4 bits | GPU, entièrement |
| LFM2-24B-A2B | 4 bits | GPU, entièrement |
| LFM3-1.7B (dense) | 8 bits | GPU, entièrement |

Le prompt système, les passages et les outils sont les mêmes pour les deux, mais le service diffère. Les passes
hébergées utilisent la température par défaut de Claude Code, sa réflexion adaptative et environ 560 jetons de contexte
qui lui sont propres. Les passes locales utilisent une température de 0 et le gabarit de chat par défaut de chaque
modèle, avec lequel Qwen3.8, Qwen3.6, Gemma 4, Inkling-2-Mini et LFM3-1.7B raisonnent avant de répondre, et Mistral
Small 4 non. Une comparaison entre modèle hébergé et modèle local mesure chaque modèle avec sa configuration de service.

Les temps sont des durées réelles par réponse, et ils ne se comparent qu'entre passes servies de la même façon. Les
modèles hébergés ont tourné sur le service du fournisseur, dont la charge varie. Les modèles locaux ont tourné un par un
sur une même station de travail équipée d'un seul GPU, en trois groupes selon l'emplacement des poids (tableau
ci-dessus) ; des poids placés surtout dans la mémoire centrale de l'ordinateur ralentissent chaque jeton généré. Un
temps hébergé comparé à un temps local, ou des temps locaux de groupes différents, mesurent le matériel autant que le
modèle. Les temps de recherche (embedding et reranking) ont tous été mesurés sur cette station de travail et se
comparent entre eux (section 6.3).

## 6 Expériences et résultats

### 6.1 Bruit de répétition

Un écart de 2 à 4 réponses entre deux passes reste dans le bruit, d'après trois sources mesurées :

- **Génération.** Haiku 5.5 a répondu deux fois à partir des mêmes passages (mode recherche, configuration finale),
  chaque passe notée à l'aveugle : 3 réponses sur 152 différaient sur la gamme A (139 justes, 140 dans la passe
  répétée) et 4 sur 226 sur la gamme B (206 les deux fois).
- **Notation.** La nouvelle notation à l'aveugle a modifié 1,0 % des notes, soit environ 2 réponses par gamme.
- **Passes en mode agent.** Deux passes de Haiku 5.5 en mode agent sur la gamme A, qui ne différaient que par le
  périmètre de la gamme et deux questions reformulées, ont obtenu 146, puis 142 selon les premières notes (4 perdues,
  aucune gagnée, aucune parmi les questions reformulées). Sur la gamme B, les passes en mode agent sur les états D2 et
  D4 ont obtenu 212, puis 214, notées à l'aveugle (8 gagnées, 6 perdues).

Chaque répétition n'a été faite qu'une fois, pour Haiku 5.5 seulement ; aucun modèle local n'a été répété. Pour donner
un ordre de grandeur, l'intervalle de Wilson à 95 % de 139 sur 152 va de 85,9 à 94,9 %, et celui de 206 sur 226 de 86,7
à 94,2 %. La figure 2 confronte à ce bruit les réponses obtenues avec les réglages finaux (sections 6.3, 6.4 et 6.8).

*Figure 2. Réponses justes par configuration, état D4, notées à l'aveugle, avec une bande de 4 réponses de part et
d'autre de la configuration finale. Les configurations hébergées utilisent Claude Haiku 5.5. L'axe commence à 72 %.*

<figure class="rkf" data-fig="answers" style="width:100%;max-width:560px;margin:1em auto"><svg viewBox="0 0 560 796" width="100%" role="img" aria-labelledby="rkf-answers-t rkf-answers-d">
<title id="rkf-answers-t">Réponses justes par configuration</title>
<desc id="rkf-answers-d">Part de réponses justes sur les gammes A et B pour la configuration finale, les modèles de recherche plus grands, l'agent et les modèles locaux, avec une bande de 4 réponses de part et d'autre de la configuration finale, le bruit de répétition. Les configurations hébergées utilisent Claude Haiku 5.5. Les nombres sont dans les tableaux 3 et D2.</desc>
<style>.rkf{--rkf-a:#2a78d6;--rkf-b:#eb6834;--rkf-c:#1baf7a;--rkf-grid:rgba(0,0,0,.12)}[data-md-color-scheme="slate"] .rkf .seg.on-a{fill:#111}[data-md-color-scheme="slate"] .rkf{--rkf-a:#3987e5;--rkf-b:#d95926;--rkf-c:#199e70;--rkf-grid:rgba(255,255,255,.16)}.rkf text{fill:var(--md-default-fg-color);font-size:13px}.rkf .tick,.rkf .sub{font-size:12px;opacity:.75}.rkf .ttl{font-weight:600}.rkf .a{fill:var(--rkf-a)}.rkf .b{fill:var(--rkf-b)}.rkf .c{fill:var(--rkf-c)}.rkf .a,.rkf .b,.rkf .c{stroke:var(--md-default-bg-color);stroke-width:2}.rkf .g{stroke:var(--rkf-grid);stroke-width:1}.rkf .hit{fill:transparent}.rkf .ba{fill:var(--rkf-a);opacity:.13}.rkf .bb{fill:var(--rkf-b);opacity:.13}.rkf .box{fill:var(--md-default-fg-color--lightest);stroke:var(--md-default-fg-color--lighter);stroke-width:1}.rkf .arr{stroke:var(--md-default-fg-color);stroke-opacity:.5;stroke-width:1.5;fill:none}.rkf .ah{fill:var(--md-default-fg-color);fill-opacity:.5}.rkf .lnk{stroke:var(--md-default-fg-color);stroke-opacity:.3;stroke-width:2}.rkf .val{font-size:11px}.rkf .seg{fill:#111;font-size:12px}.rkf .seg.on-a{fill:#fff}.rkf .muted{opacity:.75;font-style:italic}</style>
<circle class="a" cx="220.0" cy="16.0" r="5"/><text x="230" y="20">Gamme A</text>
<path class="b" d="M310.0 9.5L316.5 16.0L310.0 22.5L303.5 16.0Z"/><text x="322" y="20">Gamme B</text>
<rect class="ba" x="220" y="30" width="24" height="12"/><text class="sub" x="250" y="40">à 4 réponses ou moins de la configuration finale</text>
<text class="ttl" x="220" y="74">Gamme A</text>
<rect class="ba" x="448.6" y="86" width="70.2" height="308"/>
<line class="g" x1="220.0" y1="86" x2="220.0" y2="394"/>
<text class="tick" x="220.0" y="410" text-anchor="middle">72 %</text>
<line class="g" x1="273.3" y1="86" x2="273.3" y2="394"/>
<text class="tick" x="273.3" y="410" text-anchor="middle">76 %</text>
<line class="g" x1="326.7" y1="86" x2="326.7" y2="394"/>
<text class="tick" x="326.7" y="410" text-anchor="middle">80 %</text>
<line class="g" x1="380.0" y1="86" x2="380.0" y2="394"/>
<text class="tick" x="380.0" y="410" text-anchor="middle">84 %</text>
<line class="g" x1="433.3" y1="86" x2="433.3" y2="394"/>
<text class="tick" x="433.3" y="410" text-anchor="middle">88 %</text>
<line class="g" x1="486.7" y1="86" x2="486.7" y2="394"/>
<text class="tick" x="486.7" y="410" text-anchor="middle">92 %</text>
<line class="g" x1="540.0" y1="86" x2="540.0" y2="394"/>
<text class="tick" x="540.0" y="410" text-anchor="middle">96 %</text>
<text x="208" y="104" text-anchor="end">Configuration finale, deux passes</text>
<g><title>Gamme A, Configuration finale, deux passes: 139 sur 152 (91,4 %)</title><circle class="hit" cx="479.3" cy="100.0" r="11"/><circle class="a" cx="479.3" cy="100.0" r="5"/></g>
<g><title>Gamme A, Configuration finale, deux passes: 140 sur 152 (92,1 %)</title><circle class="hit" cx="488.1" cy="100.0" r="11"/><circle class="a" cx="488.1" cy="100.0" r="5"/></g>
<text x="208" y="132" text-anchor="end">Reranker Qwen3 0.6B</text>
<g><title>Gamme A, Reranker Qwen3 0.6B: 143 sur 152 (94,1 %)</title><circle class="hit" cx="514.4" cy="128.0" r="11"/><circle class="a" cx="514.4" cy="128.0" r="5"/></g>
<text x="208" y="160" text-anchor="end">Reranker Qwen3 4B</text>
<g><title>Gamme A, Reranker Qwen3 4B: 142 sur 152 (93,4 %)</title><circle class="hit" cx="505.6" cy="156.0" r="11"/><circle class="a" cx="505.6" cy="156.0" r="5"/></g>
<text x="208" y="188" text-anchor="end">Embedding 4B, reranker 0.6B</text>
<g><title>Gamme A, Embedding 4B, reranker 0.6B: 144 sur 152 (94,7 %)</title><circle class="hit" cx="523.2" cy="184.0" r="11"/><circle class="a" cx="523.2" cy="184.0" r="5"/></g>
<text x="208" y="216" text-anchor="end">Les deux modèles Qwen3 4B</text>
<g><title>Gamme A, Les deux modèles Qwen3 4B: 142 sur 152 (93,4 %)</title><circle class="hit" cx="505.6" cy="212.0" r="11"/><circle class="a" cx="505.6" cy="212.0" r="5"/></g>
<text x="208" y="244" text-anchor="end">Agent à trois outils</text>
<g><title>Gamme A, Agent à trois outils: 142 sur 152 (93,4 %)</title><circle class="hit" cx="505.6" cy="240.0" r="11"/><circle class="a" cx="505.6" cy="240.0" r="5"/></g>
<text x="208" y="272" text-anchor="end">Qwen3.6, local</text>
<g><title>Gamme A, Qwen3.6, local: 134 sur 152 (88,2 %)</title><circle class="hit" cx="435.4" cy="268.0" r="11"/><circle class="a" cx="435.4" cy="268.0" r="5"/></g>
<text x="208" y="300" text-anchor="end">Gemma 4, local</text>
<g><title>Gamme A, Gemma 4, local: 135 sur 152 (88,8 %)</title><circle class="hit" cx="444.2" cy="296.0" r="11"/><circle class="a" cx="444.2" cy="296.0" r="5"/></g>
<text x="208" y="328" text-anchor="end">Agent Gemma 4, local</text>
<text class="sub muted" x="226" y="328">non mesuré</text>
<text x="208" y="356" text-anchor="end">Inkling-2-Mini, local</text>
<g><title>Gamme A, Inkling-2-Mini, local: 136 sur 152 (89,5 %)</title><circle class="hit" cx="453.0" cy="352.0" r="11"/><circle class="a" cx="453.0" cy="352.0" r="5"/></g>
<text x="208" y="384" text-anchor="end">LFM3-1.7B, local</text>
<g><title>Gamme A, LFM3-1.7B, local: 124 sur 152 (81,6 %)</title><circle class="hit" cx="347.7" cy="380.0" r="11"/><circle class="a" cx="347.7" cy="380.0" r="5"/></g>
<text class="ttl" x="220" y="442">Gamme B</text>
<rect class="bb" x="451.7" y="454" width="47.2" height="308"/>
<line class="g" x1="220.0" y1="454" x2="220.0" y2="762"/>
<text class="tick" x="220.0" y="778" text-anchor="middle">72 %</text>
<line class="g" x1="273.3" y1="454" x2="273.3" y2="762"/>
<text class="tick" x="273.3" y="778" text-anchor="middle">76 %</text>
<line class="g" x1="326.7" y1="454" x2="326.7" y2="762"/>
<text class="tick" x="326.7" y="778" text-anchor="middle">80 %</text>
<line class="g" x1="380.0" y1="454" x2="380.0" y2="762"/>
<text class="tick" x="380.0" y="778" text-anchor="middle">84 %</text>
<line class="g" x1="433.3" y1="454" x2="433.3" y2="762"/>
<text class="tick" x="433.3" y="778" text-anchor="middle">88 %</text>
<line class="g" x1="486.7" y1="454" x2="486.7" y2="762"/>
<text class="tick" x="486.7" y="778" text-anchor="middle">92 %</text>
<line class="g" x1="540.0" y1="454" x2="540.0" y2="762"/>
<text class="tick" x="540.0" y="778" text-anchor="middle">96 %</text>
<text x="208" y="472" text-anchor="end">Configuration finale, deux passes</text>
<g><title>Gamme B, Configuration finale, deux passes: 206 / 206 sur 226 (91,2 %)</title><circle class="hit" cx="475.3" cy="468.0" r="11"/><path class="b" d="M475.3 461.5L481.8 468.0L475.3 474.5L468.8 468.0Z"/></g>
<text x="208" y="500" text-anchor="end">Reranker Qwen3 0.6B</text>
<g><title>Gamme B, Reranker Qwen3 0.6B: 207 sur 226 (91,6 %)</title><circle class="hit" cx="481.2" cy="496.0" r="11"/><path class="b" d="M481.2 489.5L487.7 496.0L481.2 502.5L474.7 496.0Z"/></g>
<text x="208" y="528" text-anchor="end">Reranker Qwen3 4B</text>
<g><title>Gamme B, Reranker Qwen3 4B: 212 sur 226 (93,8 %)</title><circle class="hit" cx="510.7" cy="524.0" r="11"/><path class="b" d="M510.7 517.5L517.2 524.0L510.7 530.5L504.2 524.0Z"/></g>
<text x="208" y="556" text-anchor="end">Embedding 4B, reranker 0.6B</text>
<g><title>Gamme B, Embedding 4B, reranker 0.6B: 209 sur 226 (92,5 %)</title><circle class="hit" cx="493.0" cy="552.0" r="11"/><path class="b" d="M493.0 545.5L499.5 552.0L493.0 558.5L486.5 552.0Z"/></g>
<text x="208" y="584" text-anchor="end">Les deux modèles Qwen3 4B</text>
<g><title>Gamme B, Les deux modèles Qwen3 4B: 214 sur 226 (94,7 %)</title><circle class="hit" cx="522.5" cy="580.0" r="11"/><path class="b" d="M522.5 573.5L529.0 580.0L522.5 586.5L516.0 580.0Z"/></g>
<text x="208" y="612" text-anchor="end">Agent à trois outils</text>
<g><title>Gamme B, Agent à trois outils: 214 sur 226 (94,7 %)</title><circle class="hit" cx="522.5" cy="608.0" r="11"/><path class="b" d="M522.5 601.5L529.0 608.0L522.5 614.5L516.0 608.0Z"/></g>
<text x="208" y="640" text-anchor="end">Qwen3.6, local</text>
<text class="sub muted" x="226" y="640">non mesuré</text>
<text x="208" y="668" text-anchor="end">Gemma 4, local</text>
<text class="sub muted" x="226" y="668">non mesuré</text>
<text x="208" y="696" text-anchor="end">Agent Gemma 4, local</text>
<g><title>Gamme B, Agent Gemma 4, local: 200 sur 226 (88,5 %)</title><circle class="hit" cx="439.9" cy="692.0" r="11"/><path class="b" d="M439.9 685.5L446.4 692.0L439.9 698.5L433.4 692.0Z"/></g>
<text x="208" y="724" text-anchor="end">Inkling-2-Mini, local</text>
<g><title>Gamme B, Inkling-2-Mini, local: 201 sur 226 (88,9 %)</title><circle class="hit" cx="445.8" cy="720.0" r="11"/><path class="b" d="M445.8 713.5L452.3 720.0L445.8 726.5L439.3 720.0Z"/></g>
<text x="208" y="752" text-anchor="end">LFM3-1.7B, local</text>
<g><title>Gamme B, LFM3-1.7B, local: 169 sur 226 (74,8 %)</title><circle class="hit" cx="257.1" cy="748.0" r="11"/><path class="b" d="M257.1 741.5L263.6 748.0L257.1 754.5L250.6 748.0Z"/></g>
</svg></figure>

### 6.2 Composants de la recherche

Le reranker compte plus que tout autre composant (figure 3).

*Figure 3. Rappel à 5 et à 12 passages par méthode de recherche, état D4 ; les valeurs figurent dans le tableau D1.
L'axe commence à 0,6.*

<figure class="rkf" data-fig="recall" style="width:100%;max-width:560px;margin:1em auto"><svg viewBox="0 0 560 520" width="100%" role="img" aria-labelledby="rkf-recall-t rkf-recall-d">
<title id="rkf-recall-t">Rappel par méthode de recherche</title>
<desc id="rkf-recall-d">Nuage de points du rappel à 5 et à 12 passages pour six méthodes de recherche sur les gammes A et B. Le reranking augmente le plus le rappel ; les valeurs sont dans le tableau D1.</desc>
<style>.rkf{--rkf-a:#2a78d6;--rkf-b:#eb6834;--rkf-c:#1baf7a;--rkf-grid:rgba(0,0,0,.12)}[data-md-color-scheme="slate"] .rkf .seg.on-a{fill:#111}[data-md-color-scheme="slate"] .rkf{--rkf-a:#3987e5;--rkf-b:#d95926;--rkf-c:#199e70;--rkf-grid:rgba(255,255,255,.16)}.rkf text{fill:var(--md-default-fg-color);font-size:13px}.rkf .tick,.rkf .sub{font-size:12px;opacity:.75}.rkf .ttl{font-weight:600}.rkf .a{fill:var(--rkf-a)}.rkf .b{fill:var(--rkf-b)}.rkf .c{fill:var(--rkf-c)}.rkf .a,.rkf .b,.rkf .c{stroke:var(--md-default-bg-color);stroke-width:2}.rkf .g{stroke:var(--rkf-grid);stroke-width:1}.rkf .hit{fill:transparent}.rkf .ba{fill:var(--rkf-a);opacity:.13}.rkf .bb{fill:var(--rkf-b);opacity:.13}.rkf .box{fill:var(--md-default-fg-color--lightest);stroke:var(--md-default-fg-color--lighter);stroke-width:1}.rkf .arr{stroke:var(--md-default-fg-color);stroke-opacity:.5;stroke-width:1.5;fill:none}.rkf .ah{fill:var(--md-default-fg-color);fill-opacity:.5}.rkf .lnk{stroke:var(--md-default-fg-color);stroke-opacity:.3;stroke-width:2}.rkf .val{font-size:11px}.rkf .seg{fill:#111;font-size:12px}.rkf .seg.on-a{fill:#fff}.rkf .muted{opacity:.75;font-style:italic}</style>
<circle class="a" cx="220.0" cy="16.0" r="5"/><text x="230" y="20">Gamme A</text>
<path class="b" d="M310.0 9.5L316.5 16.0L310.0 22.5L303.5 16.0Z"/><text x="322" y="20">Gamme B</text>
<text class="ttl" x="220" y="58">Rappel à 5 passages</text>
<line class="g" x1="220.0" y1="70" x2="220.0" y2="238"/>
<text class="tick" x="220.0" y="254" text-anchor="middle">0,6</text>
<line class="g" x1="300.0" y1="70" x2="300.0" y2="238"/>
<text class="tick" x="300.0" y="254" text-anchor="middle">0,7</text>
<line class="g" x1="380.0" y1="70" x2="380.0" y2="238"/>
<text class="tick" x="380.0" y="254" text-anchor="middle">0,8</text>
<line class="g" x1="460.0" y1="70" x2="460.0" y2="238"/>
<text class="tick" x="460.0" y="254" text-anchor="middle">0,9</text>
<line class="g" x1="540.0" y1="70" x2="540.0" y2="238"/>
<text class="tick" x="540.0" y="254" text-anchor="middle">1,0</text>
<text x="208" y="88" text-anchor="end">BM25 seul</text>
<g><title>Gamme A, BM25 seul: 0,659</title><circle class="hit" cx="267.2" cy="80.0" r="11"/><circle class="a" cx="267.2" cy="80.0" r="5"/></g>
<g><title>Gamme B, BM25 seul: 0,721</title><circle class="hit" cx="316.8" cy="88.0" r="11"/><path class="b" d="M316.8 81.5L323.3 88.0L316.8 94.5L310.3 88.0Z"/></g>
<text x="208" y="116" text-anchor="end">Recherche vectorielle seule</text>
<g><title>Gamme A, Recherche vectorielle seule: 0,748</title><circle class="hit" cx="338.4" cy="108.0" r="11"/><circle class="a" cx="338.4" cy="108.0" r="5"/></g>
<g><title>Gamme B, Recherche vectorielle seule: 0,732</title><circle class="hit" cx="325.6" cy="116.0" r="11"/><path class="b" d="M325.6 109.5L332.1 116.0L325.6 122.5L319.1 116.0Z"/></g>
<text x="208" y="144" text-anchor="end">Hybride (fusion des rangs)</text>
<g><title>Gamme A, Hybride (fusion des rangs): 0,749</title><circle class="hit" cx="339.2" cy="136.0" r="11"/><circle class="a" cx="339.2" cy="136.0" r="5"/></g>
<g><title>Gamme B, Hybride (fusion des rangs): 0,781</title><circle class="hit" cx="364.8" cy="144.0" r="11"/><path class="b" d="M364.8 137.5L371.3 144.0L364.8 150.5L358.3 144.0Z"/></g>
<text x="208" y="172" text-anchor="end">Hybride + reranker bge</text>
<g><title>Gamme A, Hybride + reranker bge: 0,866</title><circle class="hit" cx="432.8" cy="164.0" r="11"/><circle class="a" cx="432.8" cy="164.0" r="5"/></g>
<g><title>Gamme B, Hybride + reranker bge: 0,905</title><circle class="hit" cx="464.0" cy="172.0" r="11"/><path class="b" d="M464.0 165.5L470.5 172.0L464.0 178.5L457.5 172.0Z"/></g>
<text x="208" y="200" text-anchor="end">Hybride + reranker Qwen3 4B</text>
<g><title>Gamme A, Hybride + reranker Qwen3 4B: 0,919</title><circle class="hit" cx="475.2" cy="192.0" r="11"/><circle class="a" cx="475.2" cy="192.0" r="5"/></g>
<g><title>Gamme B, Hybride + reranker Qwen3 4B: 0,947</title><circle class="hit" cx="497.6" cy="200.0" r="11"/><path class="b" d="M497.6 193.5L504.1 200.0L497.6 206.5L491.1 200.0Z"/></g>
<text x="208" y="228" text-anchor="end">Les deux modèles Qwen3 4B</text>
<g><title>Gamme A, Les deux modèles Qwen3 4B: 0,917</title><circle class="hit" cx="473.6" cy="220.0" r="11"/><circle class="a" cx="473.6" cy="220.0" r="5"/></g>
<g><title>Gamme B, Les deux modèles Qwen3 4B: 0,956</title><circle class="hit" cx="504.8" cy="228.0" r="11"/><path class="b" d="M504.8 221.5L511.3 228.0L504.8 234.5L498.3 228.0Z"/></g>
<text class="ttl" x="220" y="298">Rappel à 12 passages</text>
<line class="g" x1="220.0" y1="310" x2="220.0" y2="478"/>
<text class="tick" x="220.0" y="494" text-anchor="middle">0,6</text>
<line class="g" x1="300.0" y1="310" x2="300.0" y2="478"/>
<text class="tick" x="300.0" y="494" text-anchor="middle">0,7</text>
<line class="g" x1="380.0" y1="310" x2="380.0" y2="478"/>
<text class="tick" x="380.0" y="494" text-anchor="middle">0,8</text>
<line class="g" x1="460.0" y1="310" x2="460.0" y2="478"/>
<text class="tick" x="460.0" y="494" text-anchor="middle">0,9</text>
<line class="g" x1="540.0" y1="310" x2="540.0" y2="478"/>
<text class="tick" x="540.0" y="494" text-anchor="middle">1,0</text>
<text x="208" y="328" text-anchor="end">BM25 seul</text>
<g><title>Gamme A, BM25 seul: 0,733</title><circle class="hit" cx="326.4" cy="320.0" r="11"/><circle class="a" cx="326.4" cy="320.0" r="5"/></g>
<g><title>Gamme B, BM25 seul: 0,805</title><circle class="hit" cx="384.0" cy="328.0" r="11"/><path class="b" d="M384.0 321.5L390.5 328.0L384.0 334.5L377.5 328.0Z"/></g>
<text x="208" y="356" text-anchor="end">Recherche vectorielle seule</text>
<g><title>Gamme A, Recherche vectorielle seule: 0,829</title><circle class="hit" cx="403.2" cy="348.0" r="11"/><circle class="a" cx="403.2" cy="348.0" r="5"/></g>
<g><title>Gamme B, Recherche vectorielle seule: 0,800</title><circle class="hit" cx="380.0" cy="356.0" r="11"/><path class="b" d="M380.0 349.5L386.5 356.0L380.0 362.5L373.5 356.0Z"/></g>
<text x="208" y="384" text-anchor="end">Hybride (fusion des rangs)</text>
<g><title>Gamme A, Hybride (fusion des rangs): 0,862</title><circle class="hit" cx="429.6" cy="376.0" r="11"/><circle class="a" cx="429.6" cy="376.0" r="5"/></g>
<g><title>Gamme B, Hybride (fusion des rangs): 0,865</title><circle class="hit" cx="432.0" cy="384.0" r="11"/><path class="b" d="M432.0 377.5L438.5 384.0L432.0 390.5L425.5 384.0Z"/></g>
<text x="208" y="412" text-anchor="end">Hybride + reranker bge</text>
<g><title>Gamme A, Hybride + reranker bge: 0,905</title><circle class="hit" cx="464.0" cy="404.0" r="11"/><circle class="a" cx="464.0" cy="404.0" r="5"/></g>
<g><title>Gamme B, Hybride + reranker bge: 0,942</title><circle class="hit" cx="493.6" cy="412.0" r="11"/><path class="b" d="M493.6 405.5L500.1 412.0L493.6 418.5L487.1 412.0Z"/></g>
<text x="208" y="440" text-anchor="end">Hybride + reranker Qwen3 4B</text>
<g><title>Gamme A, Hybride + reranker Qwen3 4B: 0,940</title><circle class="hit" cx="492.0" cy="432.0" r="11"/><circle class="a" cx="492.0" cy="432.0" r="5"/></g>
<g><title>Gamme B, Hybride + reranker Qwen3 4B: 0,953</title><circle class="hit" cx="502.4" cy="440.0" r="11"/><path class="b" d="M502.4 433.5L508.9 440.0L502.4 446.5L495.9 440.0Z"/></g>
<text x="208" y="468" text-anchor="end">Les deux modèles Qwen3 4B</text>
<g><title>Gamme A, Les deux modèles Qwen3 4B: 0,945</title><circle class="hit" cx="496.0" cy="460.0" r="11"/><circle class="a" cx="496.0" cy="460.0" r="5"/></g>
<g><title>Gamme B, Les deux modèles Qwen3 4B: 0,962</title><circle class="hit" cx="509.6" cy="468.0" r="11"/><path class="b" d="M509.6 461.5L516.1 468.0L509.6 474.5L503.1 468.0Z"/></g>
</svg></figure>

Le reranking de la liste hybride par bge-reranker-v2-m3 ajoute environ 12 points à 5 passages. En correspondances
complètes à 5 passages, il gagne 22 questions et en perd 3 sur la gamme A (test exact de McNemar, p < 0,001), et en
gagne 32 et en perd 5 sur la gamme B (p < 0,001), comme le prévoit la littérature sur le reranking [10]. La fusion
ajoute 3 à 7 points à la seule recherche vectorielle à 8 et 12 passages, un gain significatif sur la gamme B avant
correction (19 gagnées, 7 perdues à 8, p non corrigé = 0,03) mais pas sur la gamme A (8 gagnées, 3 perdues, p = 0,23).

BM25 seul est la méthode la plus faible sur la gamme A et fait jeu égal avec la recherche vectorielle sur la gamme B :
le résultat de BEIR [9] ne se vérifie donc qu'en partie. Il est le plus faible sur les questions interlangues, où il
trouve 0,44 (gamme A) et 0,50 (gamme B) à 5, contre 0,74 et 0,63 pour la recherche vectorielle. Ces questions
expliquent environ la moitié de son retard sur la gamme A ; sur la gamme B, son avance sur les autres questions les
compense. Sur le premier état (D1, 201 questions de la gamme B, réserve de 30), BM25, la recherche vectorielle, la
fusion et le reranking ont donné 0,73, 0,77, 0,79 et 0,89 à 5.

### 6.3 Modèles de recherche

Le tableau 3 donne les réponses de Haiku 5.5 pour chaque modèle d'embedding et chaque reranker, ainsi que pour l'agent.
Les modèles de recherche sont Qwen3-Embedding-0.6B, Qwen3-Embedding-4B, bge-reranker-v2-m3 (bge), Qwen3-Reranker-0.6B
et Qwen3-Reranker-4B. Les modèles plus grands aident surtout sur les questions interlangues, et aucun gain de réponses
par rapport à la configuration finale n'est significatif.

*Tableau 3. Réponses de Haiku 5.5 par modèles de recherche et pour l'agent, réglages finaux (périmètre de la gamme,
réserve de 50, 12 passages), état D4, notées à l'aveugle. Temps : fin de cette section.*

| Recherche | Gamme A, sur 152 | Gamme B, sur 226 | Interlangue A, sur 23 | Interlangue B, sur 38 | Coût par question |
|---|---|---|---|---|---|
| Qwen3-Embedding-0.6B, bge-reranker-v2-m3 (configuration finale) | 139 ; passe répétée 140 | 206 ; passe répétée 206 | 18 ; passe répétée 19 | 31 ; passe répétée 30 | environ 0,9 s de recherche ; environ 7 600 à 7 900 jetons |
| Qwen3-Embedding-0.6B, Qwen3-Reranker-0.6B (changement de reranker) | 143 | 207 | 19 | 34 | environ 1 s de recherche |
| Qwen3-Embedding-0.6B, Qwen3-Reranker-4B | 142 | 212 | 19 | 34 | environ 4 s de recherche |
| Qwen3-Embedding-4B, Qwen3-Reranker-0.6B (option équilibrée) | 144 | 209 | 20 | 35 | environ 1 s de recherche ; embeddings de la bibliothèque recalculés |
| Qwen3-Embedding-4B, Qwen3-Reranker-4B (option qualité) | 142 | 214 | 21 | 36 | environ 4 s de recherche ; embeddings de la bibliothèque recalculés |
| Agent à trois outils | 142 | 214 | 21 | 36 | 85 092 (A) et 60 048 (B) jetons ; environ 5 appels d'outils |

**Le reranker 0.6B**, de la taille de bge, classe mieux les questions interlangues : à 12 passages, il en trouve 0,87
sur les deux gammes, contre 0,83 (A) et 0,82 (B) pour bge. Sur l'ensemble des questions, il mène sur la gamme A (0,940
contre 0,905 à 12 ; 5 correspondances complètes gagnées, aucune perdue, p = 0,06). Sur la gamme B, il fait jeu égal
dans l'ensemble (0,934 contre 0,942 à 12), car il échange du rappel dans la même langue contre du rappel interlangue.
Ses gains de réponses restent dans le bruit : 6 gagnées et 2 perdues sur la gamme A (p = 0,29), et 6 gagnées et 5
perdues sur la gamme B (p = 1,0). Il cherche à peu près à la vitesse de bge (temps ci-dessous) : son meilleur rappel
interlangue coûte donc environ 0,1 s de recherche de plus par question (1,0 s contre 0,9 s). C'est le changement de
reranker ; la configuration finale garde bge, avec lequel toutes les autres passes ont été faites.

**Le reranker 4B** fait passer le rappel à 5 de 0,866 à 0,919 sur la gamme A (8 correspondances complètes gagnées,
aucune perdue, p = 0,008) et de 0,905 à 0,947 sur la gamme B (9 gagnées, aucune perdue, p = 0,004). À 12 passages, le
nombre que reçoit le modèle, les gains se réduisent à 5 gagnées et aucune perdue sur la gamme A (p = 0,06) et à 4
gagnées et 1 perdue sur la gamme B (p = 0,38) ; à 12 sur la gamme A, le reranker 0.6B l'égale (0,940). Face aux
réponses de la configuration finale, il en gagne 4 et en perd 1 sur la gamme A (p = 0,38), et en gagne 9 et en perd 3
sur la gamme B (p = 0,15).

**Le modèle d'embedding 4B** fait passer le rappel hybride à 5 sur la gamme A de 0,749 à 0,793 et laisse la gamme B
au même niveau (0,775 contre 0,781). Son seul gain en correspondances complètes sous 0,05 se trouve sur la gamme B à 12
(13 gagnées, 4 perdues, p non corrigé = 0,049). Dès qu'un reranker le suit, il ne change rien de mesurable sur
l'ensemble des questions (p ≥ 0,2 avec bge, p ≥ 0,45 avec le reranker 4B).

Son effet apparaît sur les questions interlangues. Avec les deux modèles 4B, l'option qualité, les 38 de la gamme B
sont trouvées à 0,947 à chaque seuil, contre 0,868 avec le seul reranker 4B (3 questions de plus, sans test de
significativité) et 0,816 à 12 avec bge. Les 23 de la gamme A sont trouvées à 0,913, contre 0,826 avec bge. Sur
l'ensemble des questions, cette option a le meilleur rappel de la gamme B à chaque seuil (0,956 à 5, 0,962 à 12). À 12
passages, la paire gagne 8 correspondances complètes et en perd 4 sur la gamme A (p = 0,39), et en gagne 8 et en perd 3
sur la gamme B (p = 0,23) face à la configuration finale. Sur les réponses de la gamme B, elle en gagne 12 et en perd 4
face à la configuration finale (p = 0,077), et en gagne 11 et en perd 3 face à sa passe répétée (p = 0,06). Face au
seul reranker 4B, elle en gagne 6 et en perd 4 (p = 0,75). Elle répond à 36 des 38 questions interlangues, contre 34
avec le seul reranker 4B (sans test de significativité).

**Le modèle d'embedding 4B avec le reranker 0.6B**, l'option équilibrée, donne le meilleur rappel de la gamme A à 12
(0,949) et le meilleur score de la gamme A (144), et 209 sur la gamme B, avec 20 questions interlangues sur 23 et 35
sur 38. Il trouve les passages des questions interlangues à 0,91 (A) et 0,92 (B) à 12, contre 0,83 et 0,82 pour bge et
0,87 pour le seul reranker 0.6B. Sur la gamme B, son rappel global à 12 est au niveau de bge (0,942), car il échange du
rappel dans la même langue contre du rappel interlangue (0,921 contre 0,816). Face à la configuration finale, il en
gagne 9 et en perd 4 sur la gamme A (p = 0,27), et en gagne 9 et en perd 6 sur la gamme B (p = 0,61). Par rapport au
changement de reranker, il ajoute 1 et 2 réponses (cumul ci-dessous). C'est désormais la configuration par défaut de
l'outil d'évaluation.

En cumulant les deux gammes, face à la configuration finale : le reranker 0.6B en gagne 12 et en perd 7 (p = 0,36), le
modèle d'embedding 4B avec le reranker 0.6B en gagne 18 et en perd 10 (p = 0,19), le reranker 4B en gagne 13 et en perd
4 (p = 0,049) et les deux modèles 4B en gagnent 19 et en perdent 8 (p = 0,052). Les deux modèles 4B face au modèle
d'embedding 4B avec le reranker 0.6B en gagnent 9 et en perdent 6 (p = 0,61), et le modèle d'embedding 4B avec le
reranker 0.6B face au seul reranker 0.6B en gagne 10 et en perd 7 (p = 0,63). Ces tests cumulés ont été choisis après
les résultats, ne sont pas corrigés pour la multiplicité des tests et ne font pas partie des tests principaux de la
section 6.10 : le p = 0,049 du reranker 4B n'est donc pas compté comme significatif.

Les temps de recherche ci-dessous ont été mesurés en une seule séance, avec chaque modèle de recherche entièrement
chargé sur le même GPU et avec les mêmes réglages de serveur. Ils donnent un ordre de grandeur pour comparer les
modèles de recherche entre eux ; un autre matériel donne d'autres temps. Une recherche sur les 378 questions a pris
environ 0,9 s par question avec bge, 1,0 s avec le reranker 0.6B et 3,9 s avec le reranker 4B ; avec le modèle
d'embedding 4B, 1,0 s et 4,0 s : le modèle d'embedding de requête plus grand ajoute donc moins de 0,1 s par question.
Le calcul des embeddings des 27 967 fragments de la bibliothèque a pris 7 minutes avec le modèle d'embedding 0.6B et 27
avec le 4B.

Le reranker 4B seul apporte l'essentiel du gain de rappel des modèles 4B à 5 passages, pour 4 à 5 fois le temps de
recherche. Le modèle d'embedding 4B n'ajoute aucun temps de recherche mesurable ; il demande de servir un modèle plus
grand et de recalculer les embeddings de la bibliothèque (27 minutes contre 7), et il aide surtout là où beaucoup de
questions sont posées dans une autre langue que celle de leurs livres. Les tailles 8B n'ont pas été testées. Les
résultats laissent trois choix : le changement de reranker (le reranker 0.6B à la place de bge), l'option équilibrée
(le modèle d'embedding 4B avec le reranker 0.6B) et l'option qualité (les deux modèles 4B).

### 6.4 Agent contre recherche

L'agent devance la configuration finale d'une marge non significative : 9 gagnées et 6 perdues sur la gamme A
(p = 0,61), 15 gagnées et 7 perdues sur la gamme B (p = 0,13). Avec la première configuration (D2, 8 passages,
réserve de 30), l'écart sur la gamme B était de 212 contre 207 en notation à l'aveugle (15 gagnées, 10 perdues,
p = 0,42) : une meilleure recherche ne l'a donc pas réduit. Les gains de l'agent se concentrent là où le mode
recherche est le plus faible, sur les questions interlangues. Il coûte 11 fois plus de jetons sur la gamme A et 7,6 fois
plus sur la gamme B. Son temps de réponse médian, recherche comprise, vaut 2 à 3 fois celui du mode recherche, dont les
temps laissent de côté la recherche des passages (tableau D2) ; en ajoutant à ce mode environ 1 s de recherche,
l'agent prend environ 1,5 à 2 fois plus de temps.

Sur l'état D2, l'agent Haiku 5.5 a répondu à 14 des 17 questions où le mode recherche avait manqué une source. Ses
propres 13 échecs, selon les premières notes, venaient de recherches qui n'ont jamais atteint le passage (7), d'un
passage vu mais mal lu ou utilisé en partie (3), de questions combinées vues en partie seulement (2) et d'une question
sans réponse à laquelle il a répondu par une règle voisine (1). Aucune réponse n'a atteint la limite de 20 appels. Les
questions sans réponse coûtent le plus (6,7 appels d'outils et 103 550 jetons chacune), car prouver une absence
demande le plus de recherches. L'agent a cité moins de sources (0,77 contre 0,92 pour le mode recherche) bien qu'il
en ait vu 0,91 ; la cause n'a pas été examinée.

### 6.5 Jeu de données et découpage

Sur les 201 premières questions de la gamme B, répéter les en-têtes de tableau dans les morceaux de tableau et
compter les copies réimprimées comme trouvées a fait passer les échecs à 8 passages de 21 à 19, puis les corrections
de questions, avec deux livres de plus, les ont ramenés à 15. Cinq règles de découpage tirées d'un diagnostic des 21
échecs ont chacune déplacé le rappel d'une question au plus, et toutes restent désactivées. L'annexe B donne le
tableau, les causes des échecs et les règles.

Les errata ont été appliqués avant la rédaction des questions, leur effet n'a donc pas été mesuré ; un échec relevé
dans l'analyse venait d'une règle remplacée, mieux classée que sa correction parue dans un livre ultérieur.

### 6.6 Langue de la bibliothèque et expansion de requête

Sans les livres en français, les réponses du mode recherche de Haiku 5.5 sur la gamme A tombent de 136 à 113
(4 gagnées, 27 perdues, p < 0,001 ; figure 4 et tableau 4). Qwen3.8 perd à peu près autant (perte nette de 22 contre
23) : la perte vient donc de la recherche. L'agent perd moins (de 62 à 57 sur les 66 questions appariées), sans doute
parce qu'il rédige et traduit lui-même ses termes de recherche.

*Figure 4. Réponses sur la gamme A avec et sans les livres en français, sur 152 questions, 8 passages, réserve de 30,
bibliothèque entière, état D3, premières notes. L'axe commence à 100.*

<figure class="rkf" data-fig="language" style="width:100%;max-width:560px;margin:1em auto"><svg viewBox="0 0 560 202" width="100%" role="img" aria-labelledby="rkf-language-t rkf-language-d">
<title id="rkf-language-t">Réponses justes avec et sans les livres français</title>
<desc id="rkf-language-d">Réponses justes sur 152 de la gamme A avec les deux langues, avec les seuls livres anglais, et avec les seuls livres anglais plus l'expansion de requête par dictionnaire, pour deux modèles en mode recherche et pour l'agent. Les nombres sont dans le tableau 4.</desc>
<style>.rkf{--rkf-a:#2a78d6;--rkf-b:#eb6834;--rkf-c:#1baf7a;--rkf-grid:rgba(0,0,0,.12)}[data-md-color-scheme="slate"] .rkf .seg.on-a{fill:#111}[data-md-color-scheme="slate"] .rkf{--rkf-a:#3987e5;--rkf-b:#d95926;--rkf-c:#199e70;--rkf-grid:rgba(255,255,255,.16)}.rkf text{fill:var(--md-default-fg-color);font-size:13px}.rkf .tick,.rkf .sub{font-size:12px;opacity:.75}.rkf .ttl{font-weight:600}.rkf .a{fill:var(--rkf-a)}.rkf .b{fill:var(--rkf-b)}.rkf .c{fill:var(--rkf-c)}.rkf .a,.rkf .b,.rkf .c{stroke:var(--md-default-bg-color);stroke-width:2}.rkf .g{stroke:var(--rkf-grid);stroke-width:1}.rkf .hit{fill:transparent}.rkf .ba{fill:var(--rkf-a);opacity:.13}.rkf .bb{fill:var(--rkf-b);opacity:.13}.rkf .box{fill:var(--md-default-fg-color--lightest);stroke:var(--md-default-fg-color--lighter);stroke-width:1}.rkf .arr{stroke:var(--md-default-fg-color);stroke-opacity:.5;stroke-width:1.5;fill:none}.rkf .ah{fill:var(--md-default-fg-color);fill-opacity:.5}.rkf .lnk{stroke:var(--md-default-fg-color);stroke-opacity:.3;stroke-width:2}.rkf .val{font-size:11px}.rkf .seg{fill:#111;font-size:12px}.rkf .seg.on-a{fill:#fff}.rkf .muted{opacity:.75;font-style:italic}</style>
<circle class="a" cx="26.0" cy="16.0" r="5"/><text x="36" y="20">Les deux langues</text>
<path class="b" d="M170.0 9.5L176.5 16.0L170.0 22.5L163.5 16.0Z"/><text x="182" y="20">Livres anglais seuls</text>
<rect class="c" x="329.0" y="11.0" width="10" height="10"/><text x="346" y="20">Anglais seul, avec expansion</text>
<line class="g" x1="170.0" y1="46" x2="170.0" y2="178"/>
<text class="tick" x="170.0" y="194" text-anchor="middle">100</text>
<line class="g" x1="244.0" y1="46" x2="244.0" y2="178"/>
<text class="tick" x="244.0" y="194" text-anchor="middle">110</text>
<line class="g" x1="318.0" y1="46" x2="318.0" y2="178"/>
<text class="tick" x="318.0" y="194" text-anchor="middle">120</text>
<line class="g" x1="392.0" y1="46" x2="392.0" y2="178"/>
<text class="tick" x="392.0" y="194" text-anchor="middle">130</text>
<line class="g" x1="466.0" y1="46" x2="466.0" y2="178"/>
<text class="tick" x="466.0" y="194" text-anchor="middle">140</text>
<line class="g" x1="540.0" y1="46" x2="540.0" y2="178"/>
<text class="tick" x="540.0" y="194" text-anchor="middle">150</text>
<text x="158" y="76" text-anchor="end">Haiku 5.5, recherche</text>
<line class="lnk" x1="266.2" y1="72" x2="436.4" y2="72"/>
<g><title>Haiku 5.5, recherche, Les deux langues: 136</title><circle class="hit" cx="436.4" cy="72.0" r="11"/><circle class="a" cx="436.4" cy="72.0" r="5"/></g>
<text class="val" x="436.4" y="62" text-anchor="middle">136</text>
<g><title>Haiku 5.5, recherche, Livres anglais seuls: 113</title><circle class="hit" cx="266.2" cy="72.0" r="11"/><path class="b" d="M266.2 65.5L272.7 72.0L266.2 78.5L259.7 72.0Z"/></g>
<text class="val" x="266.2" y="62" text-anchor="middle">113</text>
<g><title>Haiku 5.5, recherche, Anglais seul, avec expansion: 124</title><circle class="hit" cx="347.6" cy="72.0" r="11"/><rect class="c" x="342.6" y="67.0" width="10" height="10"/></g>
<text class="val" x="347.6" y="62" text-anchor="middle">124</text>
<text x="158" y="116" text-anchor="end">Qwen3.8, recherche</text>
<line class="lnk" x1="266.2" y1="112" x2="429.0" y2="112"/>
<g><title>Qwen3.8, recherche, Les deux langues: 135</title><circle class="hit" cx="429.0" cy="112.0" r="11"/><circle class="a" cx="429.0" cy="112.0" r="5"/></g>
<text class="val" x="429.0" y="102" text-anchor="middle">135</text>
<g><title>Qwen3.8, recherche, Livres anglais seuls: 113</title><circle class="hit" cx="266.2" cy="112.0" r="11"/><path class="b" d="M266.2 105.5L272.7 112.0L266.2 118.5L259.7 112.0Z"/></g>
<text class="val" x="266.2" y="102" text-anchor="middle">113</text>
<text x="158" y="156" text-anchor="end">Haiku 5.5, agent</text>
<line class="lnk" x1="436.4" y1="152" x2="510.4" y2="152"/>
<g><title>Haiku 5.5, agent, Les deux langues: 146</title><circle class="hit" cx="510.4" cy="152.0" r="11"/><circle class="a" cx="510.4" cy="152.0" r="5"/></g>
<text class="val" x="510.4" y="142" text-anchor="middle">146</text>
<g><title>Haiku 5.5, agent, Livres anglais seuls: 136</title><circle class="hit" cx="436.4" cy="152.0" r="11"/><path class="b" d="M436.4 145.5L442.9 152.0L436.4 158.5L429.9 152.0Z"/></g>
<text class="val" x="436.4" y="142" text-anchor="middle">136</text>
</svg></figure>

*Tableau 4. Réponses sur la gamme A avec et sans les livres en français, sur 152 questions, 8 passages, réserve de 30,
bibliothèque entière, état D3.*

| Passe | Les 152 | 66 appariées | 104 en français | 48 en anglais | 15 combinées |
|---|---|---|---|---|---|
| Haiku 5.5, recherche, deux langues | 136 | 62 | 92 | 44 | 8 |
| Haiku 5.5, recherche, anglais seul | 113 | 38 | 68 | 45 | 5 |
| Haiku 5.5, recherche, anglais seul, `+expand-all` | 124 | 46 | 78 | 46 | 7 |
| Qwen3.8, recherche, deux langues | 135 | 61 | 91 | 44 | 7 |
| Qwen3.8, recherche, anglais seul | 113 | 39 | 67 | 46 | 6 |
| Haiku 5.5, agent, deux langues | 146 | 62 | 98 | 48 | 13 |
| Haiku 5.5, agent, anglais seul | 136 | 57 | 91 | 45 | 12 |

L'expansion n'aide que lorsque la bibliothèque n'a pas la langue de la question (tableau 5). Dans la bibliothèque en
anglais seul, `+expand-all` porte le rappel à 8 sur les questions appariées de 0,47 à 0,59 (à 12, de 0,50 à 0,67), et
les réponses de Haiku 5.5 de 113 à 124 (13 gagnées, 2 perdues, p = 0,007). Avec les deux langues, elle coûte du
rappel.

*Tableau 5. Rappel à 8 passages sur les 66 questions appariées de la gamme A, réserve de 30, état D3.*

| Recherche | Deux langues | Anglais seul |
|---|---|---|
| Simple | 0,91 | 0,47 |
| `+expand` | 0,89 | 0,53 |
| `+expand-all` | 0,85 | 0,59 |

Les questions interlangues du tableau 2 ne gagnent rien à l'expansion dans la bibliothèque à deux langues (D4,
périmètre de la gamme, réserve de 50). Avec bge-reranker-v2-m3, `+expand` ne change aucun classement qui compte, et
`+expand-all` trouve les mêmes passages dans l'autre langue tout en perdant 1 à 4 correspondances complètes sur chaque
gamme. Avec Qwen3-Reranker-0.6B, `+expand-all` trouve à 12 une question interlangue de plus sur la gamme A (21 contre
20 sur 23) et perd 1 à 6 correspondances complètes ailleurs (tous les p ≥ 0,25). Fusionner les listes simple et
`+expand-all` (bibliothèque entière, réserve de 30) a déplacé le rappel à 12 d'une question au plus (gamme A de 0,898
à 0,901, gamme B de 0,933 à 0,928). L'expansion se règle donc par bibliothèque : qui construit une bibliothèque sait
s'il lui manque une langue, mais on ignore avant la recherche quel livre répond à une question.

### 6.7 Passages, réserve du reranker et périmètre

Avec 12 passages, Haiku 5.5 répond à quelques questions de plus qu'avec 8, dans le bruit quand la bibliothèque
contient les deux langues. Sur la gamme A (bibliothèque entière, réserve de 30), il répond à 140 contre 138
(3 gagnées, 1 perdue, p = 0,63 ; une autre passe à 12 passages de cette configuration a obtenu 138, tableau 6), et à
129 contre 123 dans la bibliothèque en anglais seul avec `+expand-all` (7 gagnées, 1 perdue, p = 0,07). Sur la
gamme B, les deux passes à 12 passages répondent à 206 contre 203 avec 8, en notation à l'aveugle (5 gagnées,
2 perdues, p = 0,45). Le rappel de la gamme B change à peine (0,938 à 8, 0,942 à 12) : son gain vient donc du
contexte autour de passages déjà fournis ; sur la gamme A, 3 questions dont la source était classée de 9 à 12 ont
obtenu une réponse. Les jetons passent d'environ 5 700 à 7 900 par question, et le temps de réponse médian de
Haiku 5.5 de 2,5 s à 3,3 s. Aucune perte due au contexte plus long [22] n'était visible à 12 passages d'environ
1 000 caractères.

La réserve du reranker et le périmètre de la gamme changent le rappel de deux questions au plus par gamme, et ne
changent rien de mesurable à l'exactitude des réponses (tableau 6).

*Tableau 6. Rappel à 12 et réponses du mode recherche de Haiku 5.5 (premières notes) selon la réserve du reranker et
le périmètre, bge-reranker-v2-m3, 12 passages, état D4.*

| Périmètre, réserve | Rappel A | Réponses A | Rappel B | Réponses B | Passages de l'autre gamme dans les 12 premiers (questions) |
|---|---|---|---|---|---|
| Bibliothèque entière, 30 | 0,898 | 138 | 0,933 | 203 | 181 (66) |
| Gamme, 30 | 0,898 | 139 | 0,933 | 202 | 0 |
| Bibliothèque entière, 50 | 0,912 | non mesuré | 0,942 | non mesuré | 167 (62) |
| Gamme, 50 | 0,905 | 138 ; passe répétée 141 | 0,942 | 209 ; passe répétée 207 | 0 |

Le périmètre de la gamme a changé 1 réponse sur la gamme A et 9 sur la gamme B (4 gagnées, 5 perdues ; p = 1,0 dans
les deux cas), mais il tient les passages de l'autre gamme hors du contexte : dans la bibliothèque à deux gammes,
avant que les questions ne nomment leur jeu, 9 réponses fausses de l'agent, réparties sur quatre modèles, venaient des
livres de l'autre gamme.

La réserve de 50 a changé 5 réponses sur la gamme A (2 gagnées, 3 perdues, p = 1,0) et 9 sur la gamme B (8 gagnées,
1 perdue, p = 0,039). Seules 2 de ces 9 venaient d'un passage nécessaire entré dans les 12 premiers, et en notation à
l'aveugle la passe avec une réserve de 50 obtient 206 et non 209 : l'essentiel de ce gain est donc du bruit. La
configuration finale garde la réserve de 50 pour son gain de rappel, petit mais régulier, au prix d'environ 0,4 s de
plus par question qu'avec une réserve de 30.

### 6.8 Modèles

Avec les mêmes 8 passages, les quatre meilleurs modèles se tiennent à 5 réponses au plus les uns des autres (tableau 7 :
gamme A, deux langues, bibliothèque entière, réserve de 30, état D3).

*Tableau 7. Modèles en mode recherche, gamme A, état D3. Les temps sont des moyennes par réponse et ne se comparent
qu'au sein d'un même groupe d'exécution (section 5.3).*

| Modèle | Première note, sur 152 | Note à l'aveugle, sur 152 | Exécution | Temps par réponse |
|---|---|---|---|---|
| Claude Sonnet 5.5 | 138 | 138 | hébergé | 2,7 s |
| Claude Haiku 5.5 | 136 | 136 | hébergé | 3,7 s |
| Qwen3.8 Flash Next | 135 | 134 | local, surtout en mémoire centrale | 41 s |
| Qwen3.6 35B-A3B | 134 | 133 | local, presque entièrement sur le GPU | 27 s |
| Gemma 4 26B-A4B | 123 | 124 | local, entièrement sur le GPU | 14 s |
| Mistral Small 4 119B | 99 | 96 | local, surtout en mémoire centrale | 15 s |

Selon les premières notes, les quatre meilleurs modèles obtiennent de 134 à 138 (de 133 à 138 à l'aveugle) et
échouent sur les 14 mêmes questions, dont 13 où il manque un passage nécessaire parmi les 8 (la 14e était un défaut de
question, corrigé depuis). Sonnet 5.5 obtient le meilleur score, mais son avance de 2 réponses sur Haiku 5.5 est dans
le bruit. Gemma 4 lit plus souvent de travers : 11 de ses 12 échecs sur des questions que Haiku 5.5 et Qwen3.8
réussissent tous deux omettent une partie de la demande, comme une seconde date ou une condition. Mistral Small 4 écrit
environ 86 jetons par réponse sans raisonnement, lit mal des valeurs et affirme que les livres ne couvrent pas des
règles que contiennent ses passages.

Les temps locaux mêlent la quantité que chaque modèle écrit et l'emplacement de ses poids : ils ne classent donc pas
les modèles. Qwen3.8 écrit environ 520 jetons par réponse et Qwen3.6 environ 1 530, et pourtant Qwen3.8 est plus
lent, car il réside surtout en mémoire centrale ; Mistral Small 4, lui aussi surtout en mémoire centrale, égale le
temps de Gemma 4 en écrivant environ dix fois moins de jetons (Gemma 4 en écrit environ 820).

En mode agent, sur un sous-ensemble de 32 questions de la gamme B (dont 25 interlangues), dans la bibliothèque
contenant les deux gammes, Sonnet 5.5 a répondu à 32, Haiku 5.5 et Gemma 4 à 29, Qwen3.6 à 24 et Mistral Small 4 à
10. Les agents forts y sont proches du maximum : ce sous-ensemble ne sépare donc que les agents faibles des agents
forts.

Avec les réglages finaux (figure 2, tableau D2), les réponses du mode recherche de Gemma 4 sont passées de 124 à 135
(12 gagnées, 1 perdue, p = 0,003). Le changement regroupe trois réglages (périmètre, réserve, passages) et les
corrections de questions : aucun n'en a seul le mérite. Qwen3.6 est resté stable (134 contre 133 ; 8 gagnées,
7 perdues). Sur les mêmes passages, Haiku 5.5 répond à 4 questions de plus que Gemma 4 (6 gagnées, 2 perdues,
p = 0,29) et gagne 7 et perd 2 face à Qwen3.6 (p = 0,18), et Gemma 4 gagne 6 et perd 5 face à Qwen3.6 (p = 1,0).

En mode agent sur toute la gamme B, Gemma 4 répond à 14 questions de moins que l'agent Haiku 5.5 (6 gagnées,
20 perdues, p = 0,009) et à moins de questions que le mode recherche de Haiku 5.5 (p = 0,42 face à sa passe, 0,41 face
à sa passe répétée). Mais 11 de ses 26 échecs sont des réponses vides coupées à la limite de sortie de 8 192 jetons, et
l'agent Haiku 5.5 répond à 10 de ces questions ; sur les 215 autres questions, l'agent Haiku 5.5 gagne 10 et perd 6 (p
= 0,45). L'écart peut venir de la limite de sortie autant que du modèle ; ses réponses coupées n'ont pas été relancées.

Deux modèles plus récents n'ont tourné qu'avec la configuration finale, sur les deux gammes ; ce sont les seuls
modèles locaux lancés en mode recherche avec elle sur la gamme B. **Inkling-2-Mini** répond à 136 questions sur 152
sur la gamme A et à 201 sur 226 sur la gamme B, soit 3 et 5 réponses derrière Haiku 5.5, de façon non significative
(tableau D4 : p = 0,38 et 0,23 ; les deux gammes ensemble, 4 gagnées, 12 perdues, p = 0,077), et on ne peut pas le
distinguer de Gemma 4 et de Qwen3.6 avec cette taille d'échantillon. Parmi ses réponses, 10 sont vides, coupées à la
limite de sortie de 8 192 jetons. Sans ces 10 réponses, il fait jeu égal avec Haiku 5.5 : 136 contre 138 sur 148 sur
la gamme A (1 gagnée, 3 perdues, p = 0,63) et 201 contre 201 sur 220 sur la gamme B. L'écart vient surtout de
réponses qui s'emballent : dans 8 des 10 réponses coupées, son raisonnement répète le même texte jusqu'à la limite,
et doubler la limite en récupère 3. Dans cette passe annexe des 10 questions à 16 384 jetons, 6 réponses
aboutissent, dont 3 justes, et les 4 autres dépassent encore le délai de requête de 10 minutes. Avec elles, il
répond à 137 sur 152 et à 203 sur 226, soit 2 et 3 derrière Haiku 5.5 (les deux gammes ensemble, 4 gagnées,
9 perdues, p = 0,27). Les décomptes ci-dessus gardent la limite de 8 192 jetons qu'avaient tous les modèles.

**LFM3-1.7B**, environ quinze fois plus petit qu'Inkling-2-Mini ou Gemma 4, répond à 124 sur 152 (81,6 %) et à 169
sur 226 (74,8 %) ; Haiku 5.5 et Inkling-2-Mini le devancent significativement, et Gemma 4 seulement avant correction
(tableau D4, p = 0,035). Il écrit environ 2 700 à 3 000 jetons par réponse, et 21 de ses réponses sont vides à la
limite de sortie ; sans elles, Haiku 5.5 gagne encore 13 et perd 2 face à lui sur la gamme A (p = 0,007) et gagne 31
et perd 4 sur la gamme B (p < 0,001) : sa faiblesse tient donc au modèle, non à la limite de sortie (section 6.9).
À 16 384 jetons, les 21 réponses coupées aboutissent toutes, la plupart en demandant entre 8 000 et 13 600 jetons à
la relance, et 10 d'entre elles sont justes : 127 et 176, toujours significativement derrière Haiku 5.5 (les deux
gammes ensemble, 6 gagnées, 48 perdues, p < 0,001).

Les tests sur sous-ensemble (sans les réponses coupées) et les tests cumulés (les deux gammes ensemble) de cette
section ont été choisis après les résultats et ne sont pas corrigés pour la multiplicité des tests.

Sur les états antérieurs de la gamme B, l'agent Qwen3.8 a répondu à 199 des 201 questions (D1), en un temps médian
d'environ 2 minutes par réponse, avec l'essentiel de ses poids en mémoire centrale. LFM2-24B-A2B a répondu juste dans
60 % des cas avec les passages fournis (D2, 8 passages), et 3 % en mode agent (D1), où il appelait à peine les outils.

### 6.9 Analyse des échecs

Pour les modèles forts, la limite est la recherche ; pour les faibles, le modèle. Le tableau 8 classe par cause les
réponses fausses du mode recherche sur la gamme B, d'après les rangs des passages reçus par chaque modèle
(8 passages, état D2, premières notes : 206 justes pour Haiku 5.5, 20 fausses), et la figure 5 regroupe les causes.

*Figure 5. Part de chaque cause dans les réponses fausses du mode recherche de chaque modèle sur la gamme B, état D2,
premières notes ; chaque barre se termine par le nombre de réponses fausses du modèle, sur 226 questions. « Passage
nécessaire non fourni » inclut les questions combinées dont une partie manque ; « Passage fourni, réponse fausse »
inclut les questions combinées dont toutes les parties sont fournies. Le nombre de réponses sans passage est presque
le même pour les trois modèles, puisqu'ils lisent les mêmes passages.*

<figure class="rkf" data-fig="failures" style="width:100%;max-width:560px;margin:1em auto"><svg viewBox="0 0 560 212" width="100%" role="img" aria-labelledby="rkf-failures-t rkf-failures-d">
<title id="rkf-failures-t">Pourquoi les réponses du mode recherche échouent</title>
<desc id="rkf-failures-d">Barres empilées, une par modèle, de la part de ses réponses fausses du mode recherche sur la gamme B, par cause : un passage nécessaire absent de ceux fournis, le passage fourni mais la réponse fausse, et une question sans réponse à laquelle le modèle répond quand même. Chaque barre se termine par le nombre de réponses fausses du modèle ; les nombres sont dans le tableau 8.</desc>
<style>.rkf{--rkf-a:#2a78d6;--rkf-b:#eb6834;--rkf-c:#1baf7a;--rkf-grid:rgba(0,0,0,.12)}[data-md-color-scheme="slate"] .rkf .seg.on-a{fill:#111}[data-md-color-scheme="slate"] .rkf{--rkf-a:#3987e5;--rkf-b:#d95926;--rkf-c:#199e70;--rkf-grid:rgba(255,255,255,.16)}.rkf text{fill:var(--md-default-fg-color);font-size:13px}.rkf .tick,.rkf .sub{font-size:12px;opacity:.75}.rkf .ttl{font-weight:600}.rkf .a{fill:var(--rkf-a)}.rkf .b{fill:var(--rkf-b)}.rkf .c{fill:var(--rkf-c)}.rkf .a,.rkf .b,.rkf .c{stroke:var(--md-default-bg-color);stroke-width:2}.rkf .g{stroke:var(--rkf-grid);stroke-width:1}.rkf .hit{fill:transparent}.rkf .ba{fill:var(--rkf-a);opacity:.13}.rkf .bb{fill:var(--rkf-b);opacity:.13}.rkf .box{fill:var(--md-default-fg-color--lightest);stroke:var(--md-default-fg-color--lighter);stroke-width:1}.rkf .arr{stroke:var(--md-default-fg-color);stroke-opacity:.5;stroke-width:1.5;fill:none}.rkf .ah{fill:var(--md-default-fg-color);fill-opacity:.5}.rkf .lnk{stroke:var(--md-default-fg-color);stroke-opacity:.3;stroke-width:2}.rkf .val{font-size:11px}.rkf .seg{fill:#111;font-size:12px}.rkf .seg.on-a{fill:#fff}.rkf .muted{opacity:.75;font-style:italic}</style>
<rect class="a" x="110" y="8" width="12" height="12"/><text x="128" y="19">Passage nécessaire non fourni</text>
<rect class="b" x="330" y="8" width="12" height="12"/><text x="348" y="19">Passage fourni, réponse fausse</text>
<rect class="c" x="110" y="30" width="12" height="12"/><text x="128" y="41">Réponse à une question sans réponse</text>
<line class="g" x1="110.0" y1="60" x2="110.0" y2="188"/>
<text class="tick" x="110.0" y="204" text-anchor="middle">0 %</text>
<line class="g" x1="200.0" y1="60" x2="200.0" y2="188"/>
<text class="tick" x="200.0" y="204" text-anchor="middle">25 %</text>
<line class="g" x1="290.0" y1="60" x2="290.0" y2="188"/>
<text class="tick" x="290.0" y="204" text-anchor="middle">50 %</text>
<line class="g" x1="380.0" y1="60" x2="380.0" y2="188"/>
<text class="tick" x="380.0" y="204" text-anchor="middle">75 %</text>
<line class="g" x1="470.0" y1="60" x2="470.0" y2="188"/>
<text class="tick" x="470.0" y="204" text-anchor="middle">100 %</text>
<text x="98" y="90" text-anchor="end">Haiku 5.5</text>
<g><title>Haiku 5.5, Passage nécessaire non fourni: 17 sur 20 (85 %)</title><rect class="a" x="110.0" y="75" width="306.0" height="22"/></g>
<text class="seg on-a" x="263.0" y="90" text-anchor="middle">85 %</text>
<g><title>Haiku 5.5, Passage fourni, réponse fausse: 2 sur 20 (10 %)</title><rect class="b" x="416.0" y="75" width="36.0" height="22"/></g>
<text class="seg" x="434.0" y="90" text-anchor="middle">10 %</text>
<g><title>Haiku 5.5, Réponse à une question sans réponse: 1 sur 20 (5 %)</title><rect class="c" x="452.0" y="75" width="18.0" height="22"/></g>
<text x="478" y="90">20 fausses</text>
<text x="98" y="130" text-anchor="end">Qwen3.8</text>
<g><title>Qwen3.8, Passage nécessaire non fourni: 14 sur 21 (67 %)</title><rect class="a" x="110.0" y="115" width="240.0" height="22"/></g>
<text class="seg on-a" x="230.0" y="130" text-anchor="middle">67 %</text>
<g><title>Qwen3.8, Passage fourni, réponse fausse: 6 sur 21 (29 %)</title><rect class="b" x="350.0" y="115" width="102.9" height="22"/></g>
<text class="seg" x="401.4" y="130" text-anchor="middle">29 %</text>
<g><title>Qwen3.8, Réponse à une question sans réponse: 1 sur 21 (5 %)</title><rect class="c" x="452.9" y="115" width="17.1" height="22"/></g>
<text x="478" y="130">21 fausses</text>
<text x="98" y="170" text-anchor="end">LFM2</text>
<g><title>LFM2, Passage nécessaire non fourni: 16 sur 91 (18 %)</title><rect class="a" x="110.0" y="155" width="63.3" height="22"/></g>
<text class="seg on-a" x="141.6" y="170" text-anchor="middle">18 %</text>
<g><title>LFM2, Passage fourni, réponse fausse: 66 sur 91 (73 %)</title><rect class="b" x="173.3" y="155" width="261.1" height="22"/></g>
<text class="seg" x="303.8" y="170" text-anchor="middle">73 %</text>
<g><title>LFM2, Réponse à une question sans réponse: 9 sur 91 (10 %)</title><rect class="c" x="434.4" y="155" width="35.6" height="22"/></g>
<text class="seg" x="452.2" y="170" text-anchor="middle">10 %</text>
<text x="478" y="170">91 fausses</text>
</svg></figure>

*Tableau 8. Réponses fausses du mode recherche par cause, gamme B, 226 questions, état D2.*

| Cause | Haiku 5.5 | Qwen3.8 | LFM2 |
|---|---|---|---|
| Passage fourni, réponse quand même fausse (passage mal lu, réponse incomplète) | 2 | 6 | 58 |
| Passage non fourni (rang au-delà de 8 ou aucun) | 10 | 8 | 9 |
| Combinée, seules certaines parties fournies | 6 | 5 | 6 |
| Combinée, toutes les parties fournies, réponse incomplète | 0 | 0 | 8 |
| Combinée, aucune partie fournie | 1 | 1 | 1 |
| Réponse à une question sans réponse | 1 | 1 | 9 |
| Total | 20 | 21 | 91 |

Un passage manque dans 17 des 20 réponses fausses de Haiku 5.5 et dans 14 des 21 de Qwen3.8, ainsi que dans toutes les
14 questions où les deux échouent : un meilleur modèle seul ne corrige pas celles-là. LFM2 disposait de tous les
passages nécessaires dans 66 de ses 91 réponses fausses. La gamme A montre la même répartition (8 passages, état D3,
premières notes). Réponses fausses avec le passage fourni et avec un passage manquant : Sonnet 5.5, 1 fourni et
13 manquants ; Haiku 5.5, 1 et 15 ; Qwen3.8, 3 et 14 ; Qwen3.6, 3 et 15 ; Gemma 4, 13 et 16 ; Mistral Small 4, 35
et 16 (plus 2 réponses fausses à des questions sans réponse).

La configuration finale (12 passages, état D4, notes à l'aveugle) donne à chaque modèle les mêmes passages : les
mêmes questions manquent donc d'un passage nécessaire pour tous les modèles, 15 sur la gamme A et 16 sur la gamme B.
Les modèles répondent quand même à 3 ou 4 d'entre elles sur la gamme A et à 1 sur la gamme B : 11 ou 12 réponses
fausses sur la gamme A et 15 sur la gamme B manquent donc d'un passage (tableau D3). Les modèles diffèrent par les
réponses fausses avec le passage fourni : 2 et 3 pour Haiku 5.5, 4 et 8 pour Inkling-2-Mini (réponses coupées
comprises), 6 sur la gamme A pour Gemma 4 et Qwen3.6, et 14 et 42 pour LFM3-1.7B (réponses coupées comprises).

### 6.10 Synthèse statistique

Le tableau 9 liste les 14 tests appariés sur les réponses, choisis avant les dernières passes des modèles de
recherche.

*Tableau 9. Tests principaux sur les réponses (Haiku 5.5, test exact de McNemar), avec correction de Holm sur les 14.
Les tests entre passes qui ont toutes deux des notes à l'aveugle utilisent celles-ci.*

| Comparaison | Gamme | Gagnées / perdues | p | p ajusté (Holm) |
|---|---|---|---|---|
| Livres en français retirés (D3) | A | 4 / 27 | < 0,001 | < 0,001 |
| `+expand-all`, bibliothèque en anglais seul, 8 passages (D3) | A | 13 / 2 | 0,007 | 0,10 |
| Réserve de 50 contre 30 (D4) | B | 8 / 1 | 0,039 | 0,47 |
| Qwen3-Embedding-4B avec Qwen3-Reranker-4B contre la configuration finale (D4, à l'aveugle) | B | 12 / 4 | 0,077 | 0,85 |
| Agent contre recherche, configuration finale (D4, à l'aveugle) | B | 15 / 7 | 0,13 | 1,0 |
| Qwen3-Reranker-0.6B contre bge-reranker-v2-m3 (D4, à l'aveugle) | A | 6 / 2 | 0,29 | 1,0 |
| 12 passages contre 8 (D4, à l'aveugle) | B | 5 / 2 | 0,45 | 1,0 |
| Qwen3-Embedding-4B avec Qwen3-Reranker-4B contre la configuration finale (D4, à l'aveugle) | A | 7 / 4 | 0,55 | 1,0 |
| Agent contre recherche, configuration finale (D4, à l'aveugle) | A | 9 / 6 | 0,61 | 1,0 |
| 12 passages contre 8 (D4) | A | 3 / 1 | 0,63 | 1,0 |
| Qwen3-Reranker-0.6B contre bge-reranker-v2-m3 (D4, à l'aveugle) | B | 6 / 5 | 1,0 | 1,0 |
| Réserve de 50 contre 30 (D4) | A | 2 / 3 | 1,0 | 1,0 |
| Périmètre de la gamme contre bibliothèque entière (D4) | A | 1 / 0 | 1,0 | 1,0 |
| Périmètre de la gamme contre bibliothèque entière (D4) | B | 4 / 5 | 1,0 | 1,0 |

Seule la perte due au retrait des livres en français tient après ajustement. L'expansion s'en approche le plus
(gain net de 11 réponses, environ 3 fois le bruit de répétition), puis les deux modèles 4B sur la gamme B (gain net
de 8) ; le gain net de 7 réponses de la réserve de 50 candidats se réduit avec les notes à l'aveugle (section 6.7).
Les autres réglages reposent sur de petits gains de rappel constants. Côté recherche, le reranking face à la seule
fusion des rangs à 5 passages (p < 0,001 sur les deux gammes) résiste à la correction de Holm appliquée à la
quarantaine de tests de recherche de ce rapport, tandis que le reranker 4B face à bge (p = 0,008 et 0,004) ne tient
pas. Le reranker 4B seul et le modèle d'embedding 4B avec le reranker 0.6B ont été testés sur les réponses une fois
les 14 tests fixés et n'en font pas partie. Les autres valeurs de p de ce rapport sont données par test, sans
correction.

## 7 Configuration recommandée

Utilisez le mode recherche avec les réglages du tableau 10. L'agent répond à autant de questions que l'option qualité,
pour 8 à 11 fois plus de jetons.

*Tableau 10. Configuration recommandée. Temps de recherche : section 6.3.*

| Élément | Réglage | Ce qu'il apporte | Coût |
|---|---|---|---|
| Recherche par mots-clés | BM25 sur SQLite FTS5, 50 premiers | rappel à 5 de 0,66 (A) et 0,72 (B) seule | aucun mesurable |
| Recherche vectorielle | Qwen3-Embedding-0.6B, requête préfixée d'une instruction, 50 premiers | 0,75 et 0,73 seule | un modèle d'embedding à servir |
| Fusion | fusion réciproque des rangs (reciprocal rank fusion), k = 60 | 0,75 et 0,78 ; +3 à 7 points à 8 et 12 | aucun mesurable |
| Reranking | bge-reranker-v2-m3 sur les 50 meilleurs (le réglage de l'étude) | 0,87 et 0,91 à 5, le plus fort gain d'un seul élément ; rappel à 12 de 0,905 et 0,942, rappel interlangue à 12 de 0,83 et 0,82 ; 139 et 206 réponses | un second modèle ; environ 0,9 s par question pour toute la recherche |
| Modèles de recherche, le changement de reranker | Qwen3-Reranker-0.6B à la place de bge-reranker-v2-m3 | rappel à 12 de 0,940 et 0,934, rappel interlangue à 12 de 0,87 et 0,87 ; 143 et 207 réponses ; dans le bruit | pas de nouveaux embeddings ; environ 1 s par question, 0,1 s de plus que bge |
| Modèles de recherche, l'option équilibrée | Qwen3-Embedding-4B avec Qwen3-Reranker-0.6B ; le réglage par défaut de l'outil d'évaluation | rappel à 12 de 0,949 et 0,942, rappel interlangue à 12 de 0,91 et 0,92 ; 144 et 209 réponses ; non significatif | un modèle d'embedding de 4 Go ; recalculer les embeddings de la bibliothèque (27 minutes contre 7) ; environ 1 s par question |
| Modèles de recherche, l'option qualité | Qwen3-Embedding-4B avec Qwen3-Reranker-4B ; le reranker 4B seul apporte l'essentiel du gain à 5 passages, sans nouveaux embeddings | rappel à 12 de 0,945 et 0,962, rappel interlangue à 12 de 0,91 et 0,95 ; 142 et 214 réponses ; non significatif | deux modèles de 4 Go ; recalculer les embeddings de la bibliothèque (27 minutes contre 7) ; environ 4 s par question |
| Passages | 12 | 2 et 3 réponses de plus qu'avec 8, dans le bruit | environ 7 900 jetons par question au lieu de 5 700 |
| Périmètre | la gamme de la question | aucun passage d'une autre gamme dans le contexte | l'utilisateur nomme le jeu |
| Expansion | `+expand-all`, seulement pour une bibliothèque sans aucun livre de la gamme dans la langue de la question | bibliothèque uniquement en anglais : 113 à 124 réponses sur 152 | une référence de traduction par gamme ; coûte du rappel dans une bibliothèque mixte |
| Découpage | aux titres, au plus environ 1 500 caractères, ligne de localisation, en-têtes de tableau répétés | 2 des 21 échecs supprimés, avec la prise en compte des copies | aucun |
| Modèle de chat | Claude Haiku 5.5, ou Inkling-2-Mini, Gemma 4 26B-A4B ou Qwen3.6 35B-A3B en local | 139 (140 dans une passe répétée) et 206 avec Haiku 5.5 ; 134 à 136 (A) et 201 (B, Inkling-2-Mini) en local | hébergé, ou un GPU local qui contient tout ou presque tout le modèle (médiane de 17 à 33 s par réponse sur la station de travail de l'étude) ; Inkling-2-Mini a laissé 10 des 378 réponses vides à la limite de sortie |

## 8 Limites

- **Notation par un modèle.** Hormis une question dont la note a été fixée à la main dans 7 passes (section 4.3),
  chaque décompte est le jugement d'un modèle, rendu par rapport à un enregistrement de ce qu'énonce une réponse
  correcte. La nouvelle notation à l'aveugle borne l'effet du nom du modèle à environ 1 % des notes, et un second
  correcteur s'est accordé sur 99 % des réponses, mais aucun de ces deux contrôles ne mesure l'erreur par rapport à
  une personne. Là où les deux correcteurs divergeaient, la réponse était partielle ou prudente ; les analyses
  d'échecs ont aussi trouvé et corrigé 36 défauts dans les enregistrements (annexe B.1), et il peut en rester. Les
  correcteurs sont des modèles Claude, comme les auteurs des questions et deux des modèles testés ; masquer le nom ne
  masque pas le style d'une famille, qu'un correcteur peut préférer [23].
- **Deux jeux de notes.** Les tableaux 4, 6 et 8, les figures 4 et 5 et quelques comparaisons utilisent les premières
  notes, les autres les notes à l'aveugle ; pour les mêmes réponses, les décomptes peuvent différer de 3 au plus
  d'un jeu à l'autre (tableau 6 contre tableaux 3 et D2).
- **Questions écrites par des modèles.** Leur formulation peut favoriser le vocabulaire qu'emploient les modèles, et
  d'autres défauts peuvent subsister après les corrections de l'annexe B.1.
- **Connaissances préalables.** Les modèles de chat peuvent connaître les jeux publiés grâce à leur entraînement : au
  moins deux réponses justes n'avaient aucune source parmi les passages fournis (d'autres réponses données sans un
  passage nécessaire, section 6.9, ont pu s'appuyer sur un passage partiel ou sur un autre passage valable).
- **Corrections mesurées sur les questions qui les ont révélées.** Les mêmes personnes et les mêmes agents ont construit
  les questions, le jeu de données et le système, et diagnostiqué les échecs qui ont mené aux corrections, ce qui
  favorise la configuration finale. Une dizaine de variantes de recherche ont été comparées sur ces 378 questions et la
  meilleure a été testée sur les réponses aux mêmes questions, ce qui surestime probablement son gain.
- **Jugements de pertinence incomplets.** Le rappel ne crédite que les sources listées (d'autres sources ont été
  ajoutées après des échecs) : un autre passage qui répond compte donc comme un échec. Ce biais joue contre les
  nouveaux systèmes de recherche et contre l'agent.
- **Questions dépendantes.** Des questions écrites par partie de la bibliothèque peuvent reposer sur le même passage ;
  le test de McNemar suppose l'indépendance, ses valeurs p sont donc un peu optimistes. En dehors du tableau 9 et des
  tests du reranker, elles ne sont pas corrigées pour les tests multiples.
- **Petits sous-ensembles.** Le sous-ensemble de 32 questions de l'agent est proche de son plafond pour les agents
  performants, et les questions combinées sont au nombre de 15 et 18 par gamme.
- **Répétitions uniques.** Le bruit de répétition repose sur une seule passe répétée par gamme, pour Haiku 5.5
  seulement. Les tests appariés contre la configuration finale utilisent sa première passe.
- **Mesures de rappel seules.** Les règles de découpage, la fusion et l'expansion dans la bibliothèque mixte ont été
  jugées sur le rappel, pas sur les réponses.
- **Configurations de service.** Les modèles hébergés et locaux ont tourné avec des boucles d'outils, des températures
  et des réglages de raisonnement différents. La limite de sortie de 8 192 jetons, identique pour tous les modèles, a
  tronqué 11 réponses de l'agent Gemma 4 local, 10 d'Inkling-2-Mini et 21 de LFM3-1.7B ; elles comptent comme
  fausses. Une passe annexe avec une limite doublée en récupère 3 d'Inkling-2-Mini et 10 de LFM3-1.7B ; celles de
  l'agent Gemma 4 n'ont pas été relancées (section 6.8). Sur les 10 réponses tronquées d'Inkling-2-Mini, 8 se
  terminent par du texte répété, ce que la température 0 peut favoriser. Celles de LFM3-1.7B sont de longs
  raisonnements à court de place ; sa fiche de modèle recommande une température de 0,1 avec une pénalité de
  répétition de 1,1, et les passes ont utilisé une température de 0 sans pénalité.
- **Temps.** Les temps de réponse ne classent pas les modèles par vitesse (section 5.3). Les temps de recherche sont
  des ordres de grandeur, mesurés en une seule séance ; ils classent les modèles de recherche entre eux sur un seul
  GPU, et un autre matériel donne d'autres temps.
- **Images.** Aucune question ne porte sur ce que montre une image ; le système ne recherche que du texte.
- **Deux gammes.** D'autres collections de documents, d'autres jeux, langues ou mises en page peuvent se comporter
  différemment.

## 9 Conclusion

Sur ce corpus, les cinq questions de l'introduction reçoivent les réponses suivantes.

1. **Composants.** Le reranker cross-encoder compte le plus : environ 12 points de rappel à 5 par rapport à la liste
   fusionnée, significatifs sur les deux gammes, et environ 4 à 5 de plus avec le reranker Qwen3 4B. La fusion ajoute 3
   à 7 points à la recherche vectorielle. BM25 seul est la méthode la plus faible sur la gamme A et fait jeu égal avec
   la recherche vectorielle sur la gamme B.
2. **Jeu de données.** Répéter les en-têtes de tableau dans les morceaux de tableau et compter les copies réimprimées
   ont supprimé 2 des 21 échecs ; les corrections de questions et deux livres de plus en ont supprimé 4 autres. Aucune
   règle de découpage n'a fait varier le rappel de plus d'une question sur les 201 premières questions de la gamme B ;
   sur D4, la fusion de fragments a gagné environ 2 questions de la gamme A et en a perdu 3 de la gamme B (annexe B.2).
3. **Langues.** Une bibliothèque sans la langue de la question perd 23 réponses sur 152, la seule différence de
   réponses qui résiste à la correction. L'expansion par dictionnaire en récupère environ la moitié, et n'aide que dans
   ce cas.
4. **Agent.** L'agent égale le mode recherche avec les deux modèles de recherche Qwen3 4B (142 et 214 réponses), pour
   8 à 11 fois plus de jetons. Ses gains viennent des questions interlangues, et son avance sur la configuration finale
   n'est pas significative.
5. **Modèles.** Avec les mêmes passages, Claude Sonnet 5.5, Claude Haiku 5.5, Qwen3.8 et Qwen3.6 se tiennent à
   5 réponses au plus les uns des autres (notes à l'aveugle), et leurs échecs viennent surtout de passages que la
   recherche n'a pas trouvés. Avec la configuration finale, Inkling-2-Mini, Gemma 4 et Qwen3.6 sont en retrait de 3 à 5
   réponses par rapport à Haiku 5.5 sur la gamme A, et Inkling-2-Mini de 5 sur la gamme B ; aucun écart n'est
   significatif. Mistral Small 4, LFM2 et LFM3-1.7B sont limités par le modèle, même si LFM3-1.7B répond encore
   correctement à 82 et 75 % des questions.

Entre bonnes configurations, la plupart des écarts de réponses restent dans le bruit de 2 à 4 réponses par gamme : la
configuration recommandée repose donc davantage sur les gains de rappel que sur les gains de réponses.

## 10 Travaux futurs

- **Les modèles de recherche 8B**, et des passes répétées des réponses des modèles 4B pour confirmer ou non leur gain
  sur la gamme B.
- **Les échecs restants de la gamme A** avec la configuration finale : des passages classés juste après le 12e ; des
  questions en français dont la réponse en anglais est devancée par un passage français sur un sujet voisin ; des
  questions combinées dont le second passage ne se trouve qu'en lisant le premier ; un titre de valeur séparé de sa
  phrase d'introduction ; un bloc de statistiques fait surtout d'une liste de compétences.
- **Un contexte de fragment généré** [32], pour les échecs où un fragment n'a pas son sujet, ou un titre de valeur sa
  ligne d'introduction.
- **La traduction des requêtes** par un modèle, ou un passage généré comme dans HyDE [18], face à l'expansion par
  dictionnaire.
- **Le repli sur l'agent** seulement quand la réponse du mode recherche indique « non couvert », pour cibler les échecs
  de la recherche à moindre coût.
- **Un jeu de questions plus grand et un sous-ensemble noté par des personnes**, pour resserrer les intervalles et
  étalonner le correcteur.
- **D'autres collections hétérogènes**, comme des manuels ou des réglementations, et d'autres gammes.
- **Des changements du jeu de données issus des analyses** : répéter dans le corps du texte le numéro d'une série de
  titres numérotés, donner pour légende à un tableau la ligne en gras qui le précède, et marquer une règle remplacée
  avec sa correction.

## Annexe A. Réglages

- **Requête par mots-clés.** Les mots de la question (caractères de mot Unicode), chacun entre guillemets et reliés par
  OR ; l'expansion ajoute les termes de l'autre langue sous forme d'expressions entre guillemets. FTS5 utilise le
  tokenizer unicode61, diacritiques supprimés et sans racinisation ; le classement est `bm25()`.
- **Recherche vectorielle.** Similarité cosinus exhaustive sur des vecteurs float32 (pas d'index approché). La requête
  est préfixée par « Instruct: Given a question about a tabletop role-playing game, retrieve the rulebook passages that
  answer it », puis « Query: » et la question ; les textes des fragments sont convertis en embeddings tels quels.
- **Entrées.** Les questions sont coupées à 1 000 caractères pour la recherche, et les textes envoyés aux modèles
  d'embedding et de reranking à 5 000 caractères. Le reranker note la question face au texte de chaque fragment
  candidat.
- **Rappel.** Mesuré sur les 16 meilleurs passages.
- **Modèles.** Qwen3-Embedding-0.6B, Qwen3-Embedding-4B, Qwen3-Reranker-0.6B, Qwen3-Reranker-4B et bge-reranker-v2-m3
  en poids 8 bits ; modèles de chat locaux en poids 4 bits (LFM3-1.7B en 8 bits), avec le gabarit de chat par défaut
  de chaque modèle, une température de 0, le contexte complet du modèle, une limite de sortie de 8 192 jetons et un
  délai d'expiration de 10 minutes par requête. Modèles hébergés via Claude Code 2.1.311 avec ses réglages par défaut
  et la même limite de sortie.
- **Recherche de l'agent.** Une ligne correspondante de plus de 300 caractères est affichée sous forme de fenêtre
  autour de la correspondance.
- **Notation.** La dernière ligne de réponse d'une question compte ; une réponse vide ou une erreur est fausse.

## Annexe B. Historique de l'étude

### B.1 États du jeu de données

Les défauts de questions corrigés au cours de l'étude :

- 7 questions de la gamme B avaient une seule source alors qu'un autre passage répondait tout aussi bien, ou une
  réponse attendue qui ne correspondait pas à la formulation ;
- 27 questions de la gamme B auxquelles un livre de la gamme A pouvait aussi répondre (« combien de langues un nouveau
  personnage peut-il parler ? ») ont été modifiées pour nommer leur jeu ;
- une question de la gamme A a été reformulée après que tous les modèles performants y ont mal lu un qualificatif de la
  même façon, et une autre accepte désormais l'une ou l'autre des deux valeurs qu'impriment deux livres.

Les sources ont aussi reçu des groupes optionnels, pour qu'un autre passage du même livre puisse compter. Ces
corrections et la croissance de la bibliothèque donnent quatre états (tableau B1).

*Tableau B1. États du jeu de données.*

| État | Bibliothèque | Questions |
|---|---|---|
| D1 | gamme B seule, 34 livres | les 201 premières questions de la gamme B |
| D2 | gamme B seule, 36 livres | 226 questions de la gamme B : 7 corrigées, 25 ajoutées |
| D3 | les deux gammes, 107 livres | 378 : les 152 questions de la gamme A ajoutées |
| D4 | les deux gammes, 107 livres | 378 : 2 questions de la gamme A corrigées, 27 questions de la gamme B nomment leur jeu |

### B.2 Changements du jeu de données et règles de découpage

Chaque changement du tableau B2 a été mesuré sur la recherche (recherche hybride et reranking, réserve de 30).

*Tableau B2. Recherche après les changements du jeu de données, gamme B, 201 questions, états D1 et D2.*

| Changement | Rappel à 5 | Rappel à 10 | Échecs à 8 |
|---|---|---|---|
| Premier index (D1) | 0,89 | 0,92 | 21 |
| Les morceaux de tableau répètent leur en-tête ; les copies d'une source comptent comme trouvées | 0,89 | 0,92 | 19 |
| Cinq règles de découpage, chacune seule | à 1 question près | | |
| Corrections de questions, sources alternatives, deux livres de plus (D2) | 0,91 | 0,94 | 15 |

Les 21 premiers échecs avaient ces causes : les mots de la question diffèrent de ceux du livre (5, comme une question
inventée qui demande un « prix » là où le tableau dit « coût »), un morceau de tableau sans son en-tête (3), une
question dans une autre langue que celle de son unique livre (3), un fragment dont le sujet se trouve dans le fragment
précédent (3), un passage trop long ou mêlé à un autre sujet (3), une étape cachée ou un tableau sous le mauvais titre
(2), une quasi-copie qui devance la source (1) et une question erronée (1).

Les cinq règles de découpage tirées de cette liste fusionnent les fragments frères courts, coupent les blocs longs au
paragraphe le plus proche du milieu, donnent aux encadrés leur propre fragment, coupent les longues listes nommées en
groupes qui répètent le sujet de la liste, et écrivent en chiffres les notes données par des symboles. Sur D4, la
fusion a gagné environ 2 questions de la gamme A et en a perdu 3 de la gamme B à 8 passages, et n'a pas corrigé
l'échec de la gamme A qu'elle visait. Supprimer les passages quasi dupliqués n'a pas changé le rappel. Toutes restent
désactivées.

## Annexe C. Formats de données

Les enregistrements ci-dessous montrent chaque format avec un contenu inventé.

**Question.** Un objet JSON par ligne. Chaque enregistrement contient aussi un identifiant et sa gamme ; `must` liste
les faits que vérifie le correcteur, et une source nomme le fichier du livre, l'ancre de page au-dessus de la citation
et une citation exacte. Un `group` optionnel sur les sources marque un autre passage qui répond à lui seul.

```json
{
  "lang": "en",
  "kind": "value",
  "question": "How much does a night at a roadside inn cost?",
  "answer": "5 coins a night, meals included.",
  "must": ["5 coins", "meals included"],
  "sources": [
    {"file": "books/line-a-en/example-core-book/example-core-book.md", "anchor": "p142",
     "quote": "| Roadside inn | 5 coins a night | meals included |"}
  ],
  "notes": "From the lodging table of the equipment chapter; a later supplement repeats it unchanged."
}
```

**Passages.** Trois passages tels que le modèle de chat les reçoit en mode recherche : un numéro avec le fichier et la
page du passage, le titre du livre, la ligne de localisation (livre, chemin des titres, page), puis le texte. Le
premier est un morceau de tableau, qui répète la ligne d'en-tête du tableau ; le deuxième est une règle en prose qui se
poursuit sur la page suivante, signalée par un marqueur de page ; le troisième est un passage d'univers avec un
encadré, qui garde son étiquette.

```markdown
[1] books/line-a-en/example-core-book/example-core-book.md#p142
Example Core Book
[Example Core Book › Equipment › Lodging · p. 142]

| Lodging | Price | Notes |
|---|---|---|
| Roadside inn | 5 coins a night | meals included |
| City hostel | 2 coins a night | no meals |

[2] books/line-a-en/example-core-book/example-core-book.md#p22
Example Core Book
[Example Core Book › Rules › Skill tests › Helping another character · p. 22]

A character who helps another adds one die to the test, whatever their own skill. Only one helper counts: a second
helper adds nothing.

[page p23]

If the test fails, the helper shares its consequences, as the Damage section describes.

[3] books/line-a-en/example-setting-book/example-setting-book.md#p57
Example Setting Book
[Example Setting Book › The Northern Valleys › Languages · p. 57]

The valley people speak their own tongue at home and the trade language at the markets. Few of them write either.

> **[Sidebar]** Learning the local tongue
> A traveller who spends a full season in the valleys learns enough of the local tongue to bargain.
```

**Référence de traduction.** Un tableau Markdown par gamme de livres, qui associe les termes des deux langues aux pages
où chacun apparaît ; des codes comme `CB` désignent les livres, listés en tête du fichier.

```markdown
| French | English | French source | English source | Note |
|---|---|---|---|---|
| Auberge de bord de route | Roadside inn | [LB p142] | [CB p142] | Equipment |
| Aide d'un compagnon | Helping another character | [LB p22] | [CB p22] | Rules heading |
```

**Réponse et note.** Chaque passe stocke un enregistrement de réponse et une note par question, reliés par
l'identifiant de la question. L'enregistrement de réponse nomme le modèle et le mode, liste les passages fournis
(fichier, plage de lignes, ancre de page), les pages que la réponse cite sous la forme `file#anchor` (celle que demande
le prompt système), les appels d'outils effectués (`steps`, 0 en mode recherche), la raison de l'arrêt de la
génération, les jetons et le temps écoulé. Les premières notes, et les notes des passes notées uniquement à l'aveugle,
portent la remarque du correcteur ; les nouvelles notations à l'aveugle des passes antérieures, non.

```json
{"id": "example-001", "mode": "rag", "model": "claude-haiku-5-5",
 "answer": "5 coins a night, meals included (books/line-a-en/example-core-book/example-core-book.md#p142).",
 "passages": [{"file": "books/line-a-en/example-core-book/example-core-book.md", "start_line": 6734,
               "end_line": 6740, "anchor": "p142"}],
 "citations": ["books/line-a-en/example-core-book/example-core-book.md#p142"], "steps": 0, "stop_reason": "answer",
 "prompt_tokens": 7412, "completion_tokens": 96, "wall_seconds": 3.1, "error": null}
{"id": "example-001", "correct": true, "note": "states both required facts"}
```

## Annexe D. Résultats détaillés

*Tableau D1. Rappel à 5, 8 et 12 par méthode de recherche, périmètre de la gamme, état D4. La recherche vectorielle
utilise Qwen3-Embedding-0.6B, sauf si la rangée nomme le modèle 4B.*

| Recherche | A, 5 | A, 8 | A, 12 | B, 5 | B, 8 | B, 12 |
|---|---|---|---|---|---|---|
| BM25 (FTS5) seul | 0,659 | 0,701 | 0,733 | 0,721 | 0,777 | 0,805 |
| Recherche vectorielle seule | 0,748 | 0,765 | 0,829 | 0,732 | 0,772 | 0,800 |
| Hybride (fusion des rangs des deux) | 0,749 | 0,807 | 0,862 | 0,781 | 0,837 | 0,865 |
| Hybride, bge-reranker-v2-m3 sur les 50 meilleurs | 0,866 | 0,887 | 0,905 | 0,905 | 0,938 | 0,942 |
| Hybride, Qwen3-Reranker-0.6B sur les 50 meilleurs | 0,873 | 0,908 | 0,940 | 0,897 | 0,921 | 0,934 |
| Hybride, Qwen3-Reranker-4B sur les 50 meilleurs | 0,919 | 0,940 | 0,940 | 0,947 | 0,950 | 0,953 |
| Hybride avec Qwen3-Embedding-4B | 0,793 | 0,844 | 0,868 | 0,775 | 0,847 | 0,906 |
| Idem, bge-reranker-v2-m3 sur les 50 meilleurs | 0,856 | 0,873 | 0,891 | 0,910 | 0,938 | 0,949 |
| Idem, Qwen3-Reranker-0.6B sur les 50 meilleurs | 0,882 | 0,931 | 0,949 | 0,893 | 0,921 | 0,942 |
| Idem, Qwen3-Reranker-4B sur les 50 meilleurs | 0,917 | 0,938 | 0,945 | 0,956 | 0,960 | 0,962 |

*Tableau D2. Réglages finaux (périmètre de la gamme, réserve de 50, 12 passages), état D4, notation à l'aveugle. Les
temps du mode recherche laissent de côté la recherche des passages, car ces passes lisent des passages enregistrés.
Les temps sont des médianes, car les réponses coupées à la limite de sortie gonflent les moyennes, et ne se comparent
qu'au sein d'un même groupe d'exécution (section 5.3) ; une plage couvre les passes et les gammes d'une même rangée
du tableau.*

| Modèle, mode | Exécution | Gamme A, sur 152 | Gamme B, sur 226 | Temps de réponse médian | Jetons de sortie par réponse |
|---|---|---|---|---|---|
| Haiku 5.5, recherche | hébergé | 139 (91,4 %) ; passe répétée 140 (92,1 %) | 206 (91,2 %) ; passe répétée 206 | 3,2 à 3,6 s | environ 450 |
| Haiku 5.5, agent | hébergé | 142 (93,4 %) | 214 (94,7 %) | 6,9 à 8,2 s | 1 130 à 1 280 |
| Qwen3.6 35B-A3B, recherche | GPU, presque entièrement | 134 (88,2 %) | non mesuré | 27 s | 1 590 |
| Gemma 4 26B-A4B, recherche | GPU, entièrement | 135 (88,8 %) | non mesuré | 17 s | 920 |
| Gemma 4 26B-A4B, agent | GPU, entièrement | non mesuré | 200 (88,5 %) | 41 s | 2 010 |
| Inkling-2-Mini, recherche | GPU, presque entièrement | 136 (89,5 %) | 201 (88,9 %) | 28 à 33 s | 1 060 à 1 100 |
| LFM3-1.7B (8 bits), recherche | GPU, entièrement | 124 (81,6 %) | 169 (74,8 %) | 9 à 11 s | 2 670 à 3 030 |

*Tableau D3. Réponses fausses du mode recherche par cause, configuration finale (12 passages, état D4, notes à
l'aveugle) : passage manquant / passage fourni / réponse à une question sans réponse.*

| Modèle | Gamme A | Gamme B |
|---|---|---|
| Haiku 5.5 | 11 / 2 / 0 | 15 / 3 / 2 |
| Inkling-2-Mini | 12 / 4 / 0 | 15 / 8 / 2 |
| Gemma 4 26B-A4B | 11 / 6 / 0 | non mesuré |
| Qwen3.6 35B-A3B | 11 / 6 / 1 | non mesuré |
| LFM3-1.7B | 12 / 14 / 2 | 15 / 42 / 0 |

Les réponses coupées à la limite de sortie dont le passage était fourni comptent dans « passage fourni » : 1 et 4 pour
Inkling-2-Mini, 4 et 10 pour LFM3-1.7B. Les autres réponses coupées n'avaient pas leur passage et comptent dans
« passage manquant ».

*Tableau D4. Tests appariés des modèles locaux avec la configuration finale (test exact de McNemar, notes à l'aveugle ;
valeurs de p par test, non corrigées). Les gains et les pertes s'entendent pour le modèle nommé en premier.*

| Comparaison | Gamme | Gagnées / perdues | p |
|---|---|---|---|
| Inkling-2-Mini face à Haiku 5.5 | A | 1 / 4 | 0,38 |
| Inkling-2-Mini face à Haiku 5.5 | B | 3 / 8 | 0,23 |
| Inkling-2-Mini face à Gemma 4 | A | 6 / 5 | 1,0 |
| Inkling-2-Mini face à Qwen3.6 | A | 8 / 6 | 0,79 |
| LFM3-1.7B face à Haiku 5.5 | A | 2 / 17 | < 0,001 |
| LFM3-1.7B face à Haiku 5.5 | B | 4 / 41 | < 0,001 |
| LFM3-1.7B face à Gemma 4 | A | 6 / 17 | 0,035 |
| LFM3-1.7B face à Inkling-2-Mini | A | 3 / 15 | 0,008 |
| LFM3-1.7B face à Inkling-2-Mini | B | 8 / 40 | < 0,001 |

## Références

1. Lewis, Perez, Piktus, Petroni, Karpukhin, Goyal, Küttler, Lewis, Yih, Rocktäschel, Riedel, Kiela (2020).
   Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. NeurIPS 2020. <https://arxiv.org/abs/2005.11401>
2. Gao, Xiong, Gao, Jia, Pan, Bi, Dai, Sun, Wang, Wang (2023). Retrieval-Augmented Generation for Large Language
   Models: A Survey. Prépublication arXiv. <https://arxiv.org/abs/2312.10997>
3. Robertson, Zaragoza (2009). The Probabilistic Relevance Framework: BM25 and Beyond. Foundations and Trends in
   Information Retrieval 3(4):333-389. <https://dl.acm.org/doi/10.1561/1500000019>
4. Projet SQLite. SQLite FTS5 Extension. Documentation officielle. <https://www.sqlite.org/fts5.html>
5. Karpukhin, Oğuz, Min, Lewis, Wu, Edunov, Chen, Yih (2020). Dense Passage Retrieval for Open-Domain Question
   Answering. EMNLP 2020. <https://arxiv.org/abs/2004.04906>
6. Zhao, Liu, Ren, Wen (2024). Dense Text Retrieval Based on Pretrained Language Models: A Survey. ACM Transactions on
   Information Systems 42(4), article 89. <https://arxiv.org/abs/2211.14876>
7. Cormack, Clarke, Büttcher (2009). Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning
   Methods. SIGIR 2009, p. 758-759. <https://dl.acm.org/doi/10.1145/1571941.1572114>
8. Bruch, Gai, Ingber (2024). An Analysis of Fusion Functions for Hybrid Retrieval. ACM Transactions on Information
   Systems 42(1), article 20. <https://arxiv.org/abs/2210.11934>
9. Thakur, Reimers, Rücklé, Srivastava, Gurevych (2021). BEIR: A Heterogenous Benchmark for Zero-shot Evaluation of
   Information Retrieval Models. NeurIPS 2021 Datasets and Benchmarks Track. <https://arxiv.org/abs/2104.08663>
10. Nogueira, Cho (2019). Passage Re-ranking with BERT. Prépublication arXiv. <https://arxiv.org/abs/1901.04085>
11. BAAI. BAAI/bge-reranker-v2-m3 model card. Hugging Face. <https://huggingface.co/BAAI/bge-reranker-v2-m3>
12. Chen, Xiao, Zhang, Luo, Lian, Liu (2024). M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity
    Text Embeddings Through Self-Knowledge Distillation. Findings of ACL 2024, p. 2318-2335.
    <https://aclanthology.org/2024.findings-acl.137/>
13. Zhang, Li, Long, Zhang, Lin, Yang, Xie, Yang, Liu, Lin, Huang, Zhou (2025). Qwen3 Embedding: Advancing Text
    Embedding and Reranking Through Foundation Models. Prépublication arXiv. <https://arxiv.org/abs/2506.05176>
14. Zhang, Thakur, Ogundepo, Kamalloo, Alfonso-Hermelo, Li, Liu, Rezagholizadeh, Lin (2023). MIRACL: A Multilingual
    Retrieval Dataset Covering 18 Diverse Languages. Transactions of the Association for Computational Linguistics 11,
    p. 1114-1131. <https://aclanthology.org/2023.tacl-1.63/>
15. Bonifacio, Jeronymo, Abonizio, Campiotti, Fadaee, Lotufo, Nogueira (2021). mMARCO: A Multilingual Version of the
    MS MARCO Passage Ranking Dataset. Prépublication arXiv. <https://arxiv.org/abs/2108.13897>
16. Lawrie, MacAvaney, Mayfield, McNamee, Oard, Soldaini, Yang (2023). Overview of the TREC 2022 NeuCLIR Track. Actes
    de TREC 2022. <https://arxiv.org/abs/2304.12367>
17. Ballesteros, Croft (1997). Phrasal Translation and Query Expansion Techniques for Cross-language Information
    Retrieval. SIGIR 1997, p. 84-91. <https://dblp.org/rec/conf/sigir/BallesterosC97.html>
18. Gao, Ma, Lin, Callan (2023). Precise Zero-Shot Dense Retrieval without Relevance Labels. ACL 2023, p. 1762-1777.
    <https://aclanthology.org/2023.acl-long.99/>
19. Wang, Yang, Wei (2023). Query2doc: Query Expansion with Large Language Models. EMNLP 2023, p. 9414-9423.
    <https://aclanthology.org/2023.emnlp-main.585/>
20. Yang, Qi, Zhang, Bengio, Cohen, Salakhutdinov, Manning (2018). HotpotQA: A Dataset for Diverse, Explainable
    Multi-hop Question Answering. EMNLP 2018, p. 2369-2380. <https://aclanthology.org/D18-1259/>
21. Rajpurkar, Jia, Liang (2018). Know What You Don't Know: Unanswerable Questions for SQuAD. ACL 2018, p. 784-789.
    <https://aclanthology.org/P18-2124/>
22. Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni, Liang (2024). Lost in the Middle: How Language Models Use Long
    Contexts. Transactions of the Association for Computational Linguistics 12, p. 157-173.
    <https://aclanthology.org/2024.tacl-1.9/>
23. Zheng, Chiang, Sheng, Zhuang, Wu, Zhuang, Lin, Li, Li, Xing, Zhang, Gonzalez, Stoica (2023). Judging
    LLM-as-a-Judge with MT-Bench and Chatbot Arena. NeurIPS 2023 Datasets and Benchmarks Track.
    <https://arxiv.org/abs/2306.05685>
24. Wang, Li, Chen, Cai, Zhu, Lin, Cao, Kong, Liu, Liu, Sui (2024). Large Language Models are not Fair Evaluators. ACL
    2024, p. 9440-9450. <https://aclanthology.org/2024.acl-long.511/>
25. Kamalloo, Dziri, Clarke, Rafiei (2023). Evaluating Open-Domain Question Answering in the Era of Large Language
    Models. ACL 2023, p. 5591-5606. <https://aclanthology.org/2023.acl-long.307/>
26. Es, James, Espinosa Anke, Schockaert (2024). RAGAs: Automated Evaluation of Retrieval Augmented Generation. EACL
    2024 System Demonstrations, p. 150-158. <https://aclanthology.org/2024.eacl-demo.16/>
27. Saad-Falcon, Khattab, Potts, Zaharia (2024). ARES: An Automated Evaluation Framework for Retrieval-Augmented
    Generation Systems. NAACL 2024. <https://arxiv.org/abs/2311.09476>
28. Yao, Zhao, Yu, Du, Shafran, Narasimhan, Cao (2023). ReAct: Synergizing Reasoning and Acting in Language Models.
    ICLR 2023. <https://arxiv.org/abs/2210.03629>
29. Trivedi, Balasubramanian, Khot, Sabharwal (2023). Interleaving Retrieval with Chain-of-Thought Reasoning for
    Knowledge-Intensive Multi-Step Questions. ACL 2023, p. 10014-10037. <https://aclanthology.org/2023.acl-long.557/>
30. Asai, Wu, Wang, Sil, Hajishirzi (2024). Self-RAG: Learning to Retrieve, Generate, and Critique through
    Self-Reflection. ICLR 2024. <https://arxiv.org/abs/2310.11511>
31. Model Context Protocol. Spécification, révision 2025-06-18.
    <https://modelcontextprotocol.io/specification/2025-06-18>
32. Anthropic (2024). Introducing Contextual Retrieval. Billet d'ingénierie, 19 septembre 2024.
    <https://www.anthropic.com/news/contextual-retrieval>
33. Qu, Tu, Bao (2025). Is Semantic Chunking Worth the Computational Cost? Findings of NAACL 2025, p. 2155-2177.
    <https://aclanthology.org/2025.findings-naacl.114/>
34. Ouyang, Qu, Zhou, Zhu, Zhang, Lin, Wang, Zhao, Jiang, Zhao, Shi, Wu, Chu, Liu, Li, Xu, Zhang, Shi, Tu, He (2025).
    OmniDocBench: Benchmarking Diverse PDF Document Parsing with Comprehensive Annotations. CVPR 2025.
    <https://arxiv.org/abs/2412.07626>
35. Blecher, Cucurull, Scialom, Stojnic (2024). Nougat: Neural Optical Understanding for Academic Documents. ICLR
    2024. <https://arxiv.org/abs/2308.13418>
36. Auer, Lysak, Nassar, Dolfi, Livathinos, Vagenas, Berrospi Ramis, Omenetti, Lindlbauer, Dinkla, Mishra, Kim, Gupta,
    Teixeira de Lima, Weber, Morin, Meijer, Kuropiatnyk, Staar (2024). Docling Technical Report. Prépublication arXiv.
    <https://arxiv.org/abs/2408.09869>
37. Wilson (1927). Probable Inference, the Law of Succession, and Statistical Inference. Journal of the American
    Statistical Association 22(158):209-212. <https://www.jstor.org/stable/2276774>
38. McNemar (1947). Note on the Sampling Error of the Difference Between Correlated Proportions or Percentages.
    Psychometrika 12(2):153-157. <https://doi.org/10.1007/BF02295996>
39. Dror, Baumer, Shlomov, Reichart (2018). The Hitchhiker's Guide to Testing Statistical Significance in Natural
    Language Processing. ACL 2018, p. 1383-1392. <https://aclanthology.org/P18-1128/>
40. Holm (1979). A Simple Sequentially Rejective Multiple Test Procedure. Scandinavian Journal of Statistics 6(2),
    p. 65-70. <https://www.jstor.org/stable/4615733>
41. Smucker, Allan, Carterette (2007). A Comparison of Statistical Significance Tests for Information Retrieval
    Evaluation. CIKM 2007, p. 623-632. <https://dl.acm.org/doi/10.1145/1321440.1321528>
42. Gerganov et contributeurs (en cours). llama.cpp: LLM inference in C/C++. Projet GitHub.
    <https://github.com/ggml-org/llama.cpp>
