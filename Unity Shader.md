Cette page contient tous les instructions spécifiques à Unity pour réaliser des shaders.
### Unity Shader

* Le Shader object contient les informations du shader, des options et des subShader. 
* Les SubShader permet de séparer le Shader Object en partie pour être compatible avec plusieurs parties, render pipelines et les options. Ils contiennent plusieurs types d'informations comme quel hardware, render pipeline et options se ce SubShader est compatible.  Des tags et une ou plusieurs passes.
* Les Passes contiennent les tags qui donnent des informations sur la Pass, les instructions adapté l'état du rendu avant que le lancement du shader et le shader program qui organisé en une ou plusieurs partie.

La programmation de shader est réagie par le paradigm Parrallel programmation ou l'ensemble des calcules est fait simultanément.

# Bibliographie 
* https://en.wikipedia.org/wiki/Shader
* 