
# Actual games to develop

---

# Experiments

## To do

- _Director's Cut_ (switching aesthetically between cameras while some else/AI plays the game)
- _Out of frame_
- _Camera shells_ (you move by firing yourself (camera) through the air to land somewhere else, unclear what combat is?)
- _My life as a shell_ (you are a shell with no control, start in darkness (or perhaps see a circle of light (the end of the barrel) then get fired out of it at some point by an AI tank you're associated with, then explode and are gone)
- _Selfie Stick_ (unclear, but a funny camera angle? Navigation by selfie?)
- _Two in a tank_ (split screen two player from inside a tank, one can steer, one can see through a slit as per real tank)
- _War photographer_ (running around AI game taking pictures to document the horrors of war)
- _Collateral damage_ (First person inside a house, maybe can't leave? Tanks maybe target you or your house?)

## Tried

- ~~_Surveillance_~~

Very obvious after doing the split screen in the sense that it's just a bunch of cameras (16) in the scene which map to specific locations in the viewport so that they form the traditional array. It would probably be nice to put some kind of filter over them for the CCTV experience? There are lots of aesthetic connotations to play with. There's the question of whether the cameras themselves should be visible in the scene? There's the question of what "more" you should do. But certainly the experience itself was pleasing as per the commit: seeing yourself passing from one camera to another, or seeing yourself in multiple cameras at the same time. Studying the wider angle, more distant cameras to find yourself as a little dot was satisfying too. It's obviously a pretty different game - not very playable, but somehow quite evocative of all the obvious ideas about surveillance, being watch, being suspected of bad behaviour (well you are firing rockets all over the place!)

- ~~_Split screen first person_~~

Implemented this rather straightforwardly. Viewing the world in first person clearly introduces _so many possibilities_. And indeed this is probably generalisable to cameras as a whole - the way you perceive space has an enormous impact on everything about the game. First person felt much more intimate and immediate and you can see detail, of course, but then also it becomes possible to hide, for example. It was an exciting first step.

---

# Design journal

## 2018-01-07 13:39, in which I write a couple of words about starting on a couple of camera experiments

Given that the first prototype challenge for CART 415 is not just Light but also Camera, it makes sense to acquaint myself a bit with thinking about that aspect of things as well. So I at least popped together the spit screen view just to have had at least a little experience there. It was super easy and, as above in the (experiments)[#experiments] section, it felt really generative and powerful to see the world from that new perspective, quite exciting. So I foresee working with Camera being quite a fun project here and I can already thinking of a number of ideas. I should do a formal brainstorm, but

- The idea of _Cinematic cutting/editing_ has a lot of potential, both in terms of player-controlled cuts (whether for aesthetics, as a 'power', or for some other reason), CPU controlled cuts (again, could be aesthetic, could be something else)
- The idea of _Surveillance_ is clearly powerful. I'm particularly drawn to the aesthetics of surveillance - static shot, grainy, not necessarily helpful in the context of being someone in the scene moving around. Again you could imagine being the surveillor or the surveilled.
- The idea of things being _Out of the frame_ and therefore unseen but still existing/present. Like the idea that things could be taking place you can't see.
- The idea of _Shooting camera_ (funny reversal of words there too actually) so that you actually fire the camera (yourself if we're talking FPS) in order to move, rather than keys to move

The camera thing (and the desire to consider a version of the game where you're _not_ the tank) also leads me to want to implement some AI for the game so that I can have tanks doing their own thing in the scene separate from the player, who can then act at a meta level. I found a tutorial online that looks feasible so I'll go through that today or tomorrow for fun.
