Welcome to the Pygame_Sprite_Manager wiki!

# fonction
## class spriteM

* __init__
<span style="color:blue">self</span>, path_(chemin de l'image stockée)_, x=0, y=0 _(x,y -> coordonées de render de l'image stockée)_
* load
self, path _(chemin de l'image stockée)_, x="none", y="none" _(x,y -> coordonées de render de l'image stockée)_
* frames
self, tx, ty _(coordonées d'une image dans le sprite)_, maxFrames=0 _(nombre de decoupes à faire ,de base le maximum)_, path="none" _(chemin de l'image stockée)_
* render
self, x="none", y="none"_(x,y -> coordonées de rendu de l'image, de base celle stocké à l'init)_, frame=0 _(frame rendu)_
* render_rot
self, angle=0 _(angle de la rotation)_, x="none", y="none" _(x,y -> coordonées de rendu de l'image, de base celle stocké à l'init)_, frame=0 _(frame rendu)_

## class anime

* __init__
self, imgObj_spriteM, tick, frameListe, x, y
* render
self, x="none", y="none"