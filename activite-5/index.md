# Plan d'Activité : "Prompt Engineering", générer une image par IA.


##  1. Déroulement

### Phase 1 : Le cadre (~5 minutes)
1. **Préparation :** L'enseignant prépare à l'avance un **pack d'images de référence** (une dizaine de personnalités célèbres, de personnages de jeux vidéo ou de mangas) projeté ou distribué au début de la période. Il est préférable de donner des copies physiques aux élèves afin qu'ils puissent vérifier quand ils en ont besoin plutôt que de regarder au tableau. 
2. **Consigne :** Chaque groupe de 2 à 4 reçoit une cible du pack (la même pour tous, ou différente par groupe selon le temps disponible) et doit rédiger, sur support de travail, le prompt qu'il pense le plus efficace pour que l'IA génère *le personnage choisi*.
3. **Rappel des bonnes pratiques (avant la première génération) :** L'enseignant projette la structure recommandée d'un prompt et annonce les règles de sécurité (pas de donnée personnelle réelle, pas de personnalisation malveillante).

### Phase 2 : Génération et critique collective (~20 minutes)
1. **Passage à la generation :** L'enseignant, tour par tour, saisit le prompt de chaque groupe devant la classe et lance la génération.
2. **Analyse en classe :** Pour chaque image produite, la classe critique collectivement :
    *   **Ressemble-t-on à la cible ?** (visage, cheveux, tenue, attributs distinctifs)
    *   **Quel mot du prompt a manqué ou a été mal interprété ?** (couleurs de cheveux, accessoires emblématiques, style artistique)
    *   **Le prompt contenait-il des ambiguïtés ?** (mots trop vagues, contradictions, ordres mal hiérarchisés)
3. **Optimisation :** La classe vient recréer le prompt ensemble ; l'enseignant régénère l'image avec la version améliorée. On compare les deux résultats côte à côte.
4. **Rotation :** On recommence avec le prompt du groupe suivant, en capitalisant sur les apprentissages des tours précédents (les prompts des groupes suivants s'améliorent logiquement).

### Phase 3 : Formalisation (~10 minutes)
1. L'enseignant consolide au tableau la structure d'un prompt efficace construite collectivement : sujet + attributs distinctifs + style + technique.
2. On introduit la notion d'**itération** : le premier prompt n'est jamais le bon, c'est la boucle critique prompt > résultat > correction qui produit la qualité.
3. On aborde brièvement les limites et les enjeux : l'IA ne "connaît" pas la personne, elle recompose des motifs statistiques ; d'où les questions de droit à l'image, de deepfake et de responsabilité.

##  2. Objectifs

*   **Comprendre :** qu'un prompt est une interface de programmation en langage trivial, la précision du vocabulaire détermine directement le résultat.
*   **Maîtriser :** décomposer une cible visuelle en attributs descriptifs (traits, couleurs, accessoires, etc) exploitables par une IA.
*   **Appliquer :** la démarche itérative (générer > critiquer > reformuler > régénérer).
*   **Prendre du recul :** identifier les limites techniques (hallucinations, biais, perte de ressemblance) et éthiques (droit à l'image) de la génération par IA.

##  3. Contenu

| Concept | Explication | Exemple concret en classe |
| :--- | :--- | :--- |
| **La précision lexicale** | L'IA ne devine pas : chaque mot utile ajoute une contrainte. | "Cheveux noirs" vs  "carrés courts, noir bleuté, mèche blanche sur le front". |
| **Les attributs distinctifs** | Ce qui rend la personne *reconnaissable* : coiffure, accessoires, tenue signature. | Le chapeau, la cicatrice, la couleur emblématique d'un personnage. |
| **La structure du prompt** | Un ordre efficace : sujet > attributs > style > technique (éclairage, cadrage, médium). | "Personnage de manga, cheveux..., style encre et aplat de couleur, plan rapproché". |
| **L'itération** | Un prompt est un brouillon ; on corrige entre deux générations. | Comparaison visuelle J1 (prompt brut) vs J2 (prompt optimisé par la classe). |
| **Les hallucinations/biais** | L'IA mélange des motifs d'entraînement ; elle peut « ajouter » des traits qui n'existent pas. | Un personnage généré avec les attributs d'un autre personnage célèbre. |
| **Le droit à l'image** | Générer le visage d'une personne réelle sans son consentement pose un problème juridique et éthique. | Discussion : que se passe-t-on si l'image est publiée ? Qui est responsable ? |

##  4. Prérequis
*   Avoir manipulé un outil de génération d'image par IA (au moins une génération préalable, même informelle).
*   Savoir formuler une consigne écrite claire.
*   Notion de base sur l'identité numérique (lien direct avec l'Activité 4 : ce que mes données produisent en ligne).

##  5. Matériel
*   Pack d'images de référence (célébrités, personnages de jeux/mangas), projeté ou imprimé.
*   Un outil de génération d'image par IA accessible (compte enseignant, génération projetée en direct).
*   Supports de travail pour la rédaction des prompts par groupe.
*   Projecteur pour afficher les résultats côte à côte (prompt v1 vs prompt v2).

##  6. Difficultés Possibles et Atténuation
| Difficulté Anticipée | Explication du problème | Stratégie d'Atténuation |
| :--- | :--- | :--- |
| **Prompt trop vague.** | Les élèves écrivent "génère [célébrité]" en supposant que l'IA "connaît" la personne. | Faire générer le prompt minimal *en premier* pour montrer l'échec, puis décomposer la cible : "Qu'est-ce qui rend cette personne unique ?" |
| **Critique goûts vs critique technique.** | La classe se limite à "l'image est moche/jolie" sans analyser le lien prompt => résultat. | Imposer des questions de critique ciblées : "Quel mot du prompt aurait pu produire cet élément ?" "Quel attribut de la cible est absent de l'image ?" |
| **Frustration si l'image ne ressemble jamais.** | La ressemblance parfaite d'un visage réel reste difficile ; les élèves découragent vite. | Cadrer l'objectif : on ne vise pas le réalisme parfait mais la maîtrise du levier, comprendre quel mot produit quel changement. Montrer deux générations avec le même prompt pour illustrer le caractère aléatoire. |
| **Dérive éthique ou de mauvais usage.** | Un élève suggère de générer une personne réelle dans un but moqueur ou trompeur. | En faire un moment pédagogique immédiat (droit à l'image, deepfake) plutôt que de réprimer ; poser la question : "cette image pourrait-elle nuire à la personne représentée ?" |

##  7. Prolongements
*   **Le prompt négatif :** découvrir la liste d'exclusions (style, éléments à éviter) et mesurer son impact sur la génération.
*   **Comparaison d'outils :** générer la même cible optimisée avec deux IA différentes pour observer comment chaque modèle interprète les mêmes mots.
*   **Débat éthique :** prolongement direct de l'Activité 4 que vaut une image IA d'une personne réelle ? Quels sont les considérations des droits, du consentement, ou bien de la réputation numérique.
*   **Prompt engineering écrit :** produire en tâche finale une "fiche de bonnes pratiques" de la classe, réutilisée par les groupes des années suivantes.

##  8. Attendus du Tronc Commun
Cette activité répond directement aux objectifs de l'élève de :
* Exemplifier des usages de l’intelligence artificielle (IA).
* Intelligence artificielle [IA] : ensemble des théories et des techniques développant des programmes informatiques complexes capables de simuler certains traits de l’intelligence humaine.
