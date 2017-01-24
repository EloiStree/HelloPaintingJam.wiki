Welcome to the PaintingJam_EditionJan2017 wiki!

Visit our channel [#paintingjam](https://aframevr.slack.com/messages/paintingjam/) on the Aframe slack.

# Table of content
- [[Photos]]
- [[Artwork]]
- Needs
- Hack attempts
- Tips and tricks
- 3D scans
- Coverage
- 360 photos / videos
- Follow up after the event

# Needs
1. scaling (to reach high place, work on details, etc)
1. export (to become part of a proper workflow)
1. autosave (or at least local copy to prevent data loss on crash)
1. initial position and rotation for shared painting

For more see the TODO painting further down.

# Hack attempts

- merging JSON via URL (for multi or layers)
- physics in Apainter partly worked cf https://vatelier.net/MyDemo/ApainterPhysics/
- super-hands for in VR editing
- hierarchy of strokes
- export to Collada. Using ASSIMP code as reference. Implementing in ThreeJS (cf [comment](https://github.com/aframevr/a-painter/commit/2d3b15e289123c7dbda830a7e8e9ede679b379ab#commitcomment-20478349))
- working with Touch worked via https://github.com/chenzlabs/a-painter/tree/heroku
- JSON drag&drop didn't work but fixed via https://github.com/feiss/a-painter/tree/jsondnd

# Teaching materials
- live painting with Q&A of Vladimir

# Tips and tricks
- using Apainter with Touch
- using the inspector to
 - place reference images and models
 - add components to entities generated from a painting
 - add components to entities generated from a painting
- teleportation 
 - from the center to the periphery to organize painting in space
 - while painting (trigger on in one hand, trackpad press&release in the other)

# 3D scans
- [MolenGeek](https://sketchfab.com/models/9f9ceb71ed4c4670b99a0cfd1353ece6)
- [Michiel](https://sketchfab.com/models/1298f03ab0ab46e494db4a192766bf30)

Done with a Phab2Pro in minutes, no manual edition.

# Coverage
- https://www.facebook.com/JamsCenter/
- https://www.facebook.com/molengeek/posts/711162535715180
- https://twitter.com/DenisOmelcenco/status/820350375152730113
- https://twitter.com/fernandojsg/status/820792246920445954
- https://twitter.com/ZsuBodi/status/820667625302884353
- https://twitter.com/maxczet/status/820661230536916993
- https://twitter.com/JamsCenter/status/820596323162460160
- https://www.meetup.com/VR-LAB-Brussels/photos/all_photos/?photoAlbumId=27549096
- Meetup https://www.meetup.com/VR-LAB-Brussels/events/235734190/

# 360 photos / videos
- https://theta360.com/s/aUe9UGmoqAzEkCx8Qq1ytNi2i

# Follow up after the event
- Emile [three.js scene to Collada exporter](https://github.com/EmileSonneveld/three.js/commit/b11336630e13841b395761c9d3c6b5c47e0b0bda)
- Fabien [a-stroke className PR](https://github.com/aframevr/a-painter/pull/186) to enable better interactions with Aframe components
- Fabien [scale.js brush](http://vatelier.net/MyDemo/ApainterPhysics/scale.js) to scale all strokes of a scene
 - [demo video](https://www.youtube.com/watch?v=tkgOLiITANg)
- initial position and rotation for shared painting could be easily done in [painter.js](https://github.com/aframevr/a-painter/blob/master/src/systems/painter.js#L26)
- persisting template items position and rotation [demo video](https://www.youtube.com/watch?v=LQ3ca31fJ_k)