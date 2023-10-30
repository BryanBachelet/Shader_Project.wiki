# Introduction : 

J’ai toujours souhaité faire de l’art pictural mais je n’ai jamais mis le temps pour apprendre, n’ai-je le talent nécessaire pour y arriver facilement. Cependant au cours de mon apprentissage à faire des jeux, du game design et de la programmation, j’ai pu découvrir les shaders. Les shaders pour les non-initiés semblent être de la magie noire qui produit des effets graphiques formidables. Les shaders m’ont tout de suite fasciné et intrigué mais je n’ai pu qu'effleurer leur contact et je n’ai jamais pu réellement apprendre à les utiliser. Ce document et ce projet sont là pour mettre un terme à ce manquement de savoir et cette frustration. L’objectif de ce document est de constituer une base de savoir sur les shaders afin de garder une trace de cet apprentissage avec résumé de concepts, des liens et tout un tas d’informations. 

Pour cadrer cet apprentissage, j’ai décidé de faire un projet de réalisation de shader avec plusieurs objectifs. Le premier est de créer un shader d’outline avec la meilleure qualité possible. Mon deuxième objectif est de créer une shader de bouclier classique. Ensuite je me suis donné un objectif plus généraliste: Réaliser 5 shaders sur Unity et 5 shaders sur Unreal dans le but d’être plus versatile et non dépendant du moteur.

-----

##  Le shader 

La première étape est de comprendre et savoir ce qu’est un shader, à quoi il sert, etc.  Un shader un programme informatique qui indique à la carte graphique la colorimétrie des pixels de l'écran de la machine. Le langague utilisé pour les shaders est le HLSL ou GLSL. 
Les premières biblothèques graphiques comme OpenGL ou DirectX ont vu le jour durant les années 1990. A cette époque le pipeline graphique qui affichait le rendu était fixe. Cela permettait aux constructeurs de carte graphique d'optimiser chaque étape. ![[opengles_1x_pipeline.gif]]

Ensuite, les besoins des utilisateurs ont changés et notamment des professionnels comme pour les productions d'animation les cartes configurables sont devenus monnaie courant. ![[opengles_20_pipeline.gif]]
Les blocs vertex shader et fragment shader sont ceux que nous pouvons programmer. 

------------
## Questions
*  Qu'est qu'un shader ?
* A quoi ça sert ?
- Qui s’en sert ?
- Comment l'utiliser ?
- Pourquoi faire des shaders ? 
- Sont-ils utilisés dans l’industrie ?
- Qu'est un pipeline graphique ?
-----------------------

- Qu’est qu’un compute shader ? 
- A quoi ça sert ?
- Qui s’en sert ?
- Comment l'utiliser ?
* 