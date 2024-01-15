# Introduction : 

J’ai toujours souhaité faire de l’art pictural mais je n’ai jamais mis le temps pour apprendre, n’ai-je le talent nécessaire pour y arriver facilement. Cependant au cours de mon apprentissage à faire des jeux, du game design et de la programmation, j’ai pu découvrir les shaders. Les shaders pour les non-initiés semblent être de la magie noire qui produit des effets graphiques formidables. Les shaders m’ont tout de suite fasciné et intrigué mais je n’ai pu qu'effleurer leur contact et je n’ai jamais pu réellement apprendre à les utiliser. Ce document et ce projet sont là pour mettre un terme à ce manquement de savoir et cette frustration. L’objectif de ce document est de constituer une base de savoir sur les shaders afin de garder une trace de cet apprentissage avec résumé de concepts, des liens et tout un tas d’informations. 

Pour cadrer cet apprentissage, j’ai décidé de faire un projet de réalisation de shader avec plusieurs objectifs. Le premier est de créer un shader d’outline avec la meilleure qualité possible. Mon deuxième objectif est de créer une shader de bouclier classique. Ensuite je me suis donné un objectif plus généraliste: Réaliser 5 shaders sur Unity et 5 shaders sur Unreal dans le but d’être plus versatile et non dépendant du moteur.

-----

##  Le shader 

La première étape est de comprendre et savoir ce qu’est un shader, à quoi il sert, etc.  Un shader un programme informatique qui indique à la carte graphique la colorimétrie des pixels de l'écran de la machine. Le langague utilisé pour les shaders est le HLSL ou GLSL. 
Les premières biblothèques graphiques comme OpenGL ou DirectX ont vu le jour durant les années 1990. A cette époque le pipeline graphique qui affichait le rendu était fixe. Cela permettait aux constructeurs de carte graphique d'optimiser chaque étape. ![[opengles_1x_pipeline.gif]]

Ensuite, les besoins des utilisateurs ont changés et notamment des professionnels comme pour les productions d'animation les cartes configurables sont devenus monnaie courant. ![[opengles_20_pipeline.gif]]
Les blocs vertex shader et fragment shader sont ceux que nous pouvons programmer. L'avantage de nouveau pipeline est de pouvoir intégrer son propre algorithme dans le pipeline. On a pu alors rajouter des multiples effets comme le Cell Shading, le bump map,etc. Cependant les cartes graphiques sont moins optimisés. 
Le shader est programme que l'on exécute directement dans la carte graphique:
* Le vertex shader est exécuté pour chaque sommet. 
* Le fragment shader est exécuté pour chaque pixel
Pour écrire ces programmes, nous allons coder des instructions et pour faire cela plusieurs languages ont été inventés pour convenir à cette tâche. Le premier est le GLSL qui est le language pour la bibliothèque graphique OpenGL et le second est le HLSL pour la bibliothèque graphique DIrectX. Pour créer un shader complète nous avons plusieurs étapes : 
* Coder un vertex shader
* Coder un fragement shader 
* Lier les shaders avec un Program Shader
### 1. Les étapes du pipeline graphique

Le pipeline graphique d'un shader ![[pipeline-detail.png]]
#### a. Vertex Shader

Le vertex shader calculent la projections des sommets des primitives à partir de l'espace 3D dans l'espace de l'écran 2D. Il s'exécute une fois par sommet. Il prends plusieurs paramètre en propriété. Dans ce shader, on va appliqué plusieurs transformation comme les animations d'un personnage sur ses vertices.

#### b. Tessellation

La tesselation sert à subdiviser les maillages de sommets afin de les réduire ou d'augmenter les détails sur un modèle. La tesselation est composé de deux shader. Le *tesselation contol shader* ou le Hull Shader  et le *tessellation evaluation shader* appeleé aussi Domain Shader.  Ces shaders peuvent servir à l'aide fonction mathématique à réduire le maillage en fonction de la distance avec la caméra. Certains algorithmes permet de suréchantillonner un maillage et d'autres permet de piocher les arrêtes et sommets les plus caractérisiques.

#### c. Geometry Shader

Le Geometry Shader permet de modifier la géométrie de chaque polygône et ainsi de créer de nouveau polygône. Il est exécuté après la tesselation et avant le fragment shader.

#### d. Clipping

L'étape du clipping est la vérification de position des sommets dans le volume de clipping. Si les points ne sont pas dans le volume alors ils ne sont pas affichés.

#### e. Rastérisation 

L'étape de rastérisation est une étape spéciale qui n'est pas géré par le programmeur mais intéressant à connaître. Le processus de rastérisation est la détermination si un pixel est couvert par une primitive et son interprétation avec la perspective.
#### f. Fragment Shader

Le fragment shader  ou le pixel shader a pour fonction de calculer la couleur de chaque pixel individuellement. Il prends ainsi des donnés en entrés à chaque pixel comme la position et renvoie une couleur.

### 2. Les différents buffers

#### a. Depth Buffer

Le Z-Buffering est une technique pour la profondeur de chaque pixel de l'écran. La profondeur est proportionnelle à la distance entre le plan de l'écran et le fragment qui été dessiné.

#### b. Color Buffer 

Le color buffer est une technique de stockage de la couleur afin de pouvoir la réutiliser une pour  des étapes qui sont après le fragment shader.

#### c. Stencil Buffer

Le stencil buffer est une extension du depth buffer et permet plus de contrôle sur les fragments affichés. 

## Shader Programmation

Pour la programmation du shader, il existe plusieurs language différents comme le GLSL présent dans OpenGL ou le HLSL présent de DirectX.
### HLSL

### Unity Shader

* Le Shader object contient les informations du shader, des options et des subShader. 
* Les SubShader permet de séparer le Shader Object en partie pour être compatible avec plusieurs parties, render pipelines et les options. Ils contiennent plusieurs types d'informations comme quel hardware, render pipeline et options se ce SubShader est compatible.  Des tags et une ou plusieurs passes.
* Les Passes contiennent les tags qui donnent des informations sur la Pass, les instructions adapté l'état du rendu avant que le lancement du shader et le shader program qui organisé en une ou plusieurs partie.

La programmation de shader est réagie par le paradigm Parrallel programmation ou l'ensemble des calcules est fait simultanément.

# Bibliographie 
* https://en.wikipedia.org/wiki/Shader
* 
------------
## Questions
*  Qu'est qu'un shader ?
* A quoi ça sert ?
- Qui s’en sert ?
- Comment l'utiliser ?
- Pourquoi faire des shaders ? 
- Sont-ils utilisés dans l’industrie ?
- Qu'est un pipeline graphique ?
- Quelle sont les étapes du pipeline graphique ?
- Qu'est qu'un vertex shader shader ?
- 
- Comment fonctionne les différrents languages ?
-----------------------

- Qu’est qu’un compute shader ? 
- A quoi ça sert ?
- Qui s’en sert ?
- Comment l'utiliser ?
* 