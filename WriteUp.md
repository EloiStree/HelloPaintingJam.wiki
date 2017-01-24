TL;DR: VR painting is really cool, it is not perfect but it works today!

Few days ago in Brussels the world first[*](#first) VR painting jam took place! The entire weekend of the 14 and 15 of January 2017 we gathered artists and hackers at MolenGeek and set up our virtual reality (VR) hardware. Saturday early morning in cold cold Brussels we started as early as 9AM, some fighting the snow from Antwerp and others like Vlad, our guest artist invited thanks to Mozilla, all the way from Germany. We installed several HTC Vive and an Oculus Rift. Making sure that we could easily (and safely!) move around without having interference from each other. 

It's great to be able to install a bunch of fancy hardware in the same space until you figure out they don't always play so well. Here are few tips that helped us: 
* there is no problem having a Vive and Rift in the same room
* you can install 2 Vive in the physical space sharing 2 base stations
* install the base stations as high as you can
* if the base stations can't see each other, plug the sync cable
* you can't install more than 2 base stations in the same space
* put tape as marking on the floor to delimit the space
* draw your chaperon based on experienced participants will be

Once that was done we had to actually decide what to do with ourselves so we briefly discussed, shown each other what was possible, what was missing, etc.

A quick trick that was found straight away was that you can use the inspector in Apainter.
1. start Apainter and use it
1. remove the HMD, start the inspector with `ctrl+alt+i`
1. modify (move, scale, delete, etc) your strokes or reference objects
1. got back to VR `f` and keep on drawing

This was a neat discovery even though it means removing then putting back the HMD and the controllers, which rapidly becomes cumbersome.

During lunch we discussed about everybody motivation for being there, discussed what could realistically be done in less than 36hrs then started to paint and code during the afternoon. As time passed the list of ideas grew ....

![Apainter on the Oculus](https://vatelier.net/MyDemo/ApainterPhysics/paintingjam/IMG_2260.JPG)
To setup Apainter with the Oculus Touch 
1. install the experimental chromium latest from webvr.info
1. enable webvr and gamepad extensions
1. use [mchen's testing instance](https://a-painter.herokuapp.com/) (cf [mchen's branch](https://github.com/chenzlabs/a-painter/tree/heroku) and [PR 164](https://github.com/aframevr/a-painter/pull/164) )

The evening we gathered in the main space to paint one after the other, from VR artists like VR_Human or artists just discovering the tool Raphaël Villegas, to hackers to random curious visiting the space for the occasion. We played a bit of pictionary or draw inspired by music or each other.

As the night settled people left one by one until the most passionate programmed and painted until the sunrise.

Thanks to all participants for trusting is with your time, thanks to VR_Human for his skills and pedagogy, thanks to Mozilla for the financial support, thanks to MolenGeek for welcoming and hosting us!

Missed it and want to come to the next one? [Join our Meetup and be notified for the next one](https://www.meetup.com/VR-LAB-Brussels/)!

<a name="first"></a>Well we think it's the first ever but if you organized one before please do let us know, we want to learn from your experience!