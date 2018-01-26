# 2017-12-28 18:12, in which we begin thinking about this project in earnest

Having finished _Sibilant Snakelikes_ this month (though I'm still contracted (by me) to write some post-mortem things) it's naturally time to start a new project. Because I'm teaching CART 415 this coming Winter semester and because I've decided to teach the course based around Unity's official TANKS! tutorial, it makes sense to me to use this as an opportunity to further explore Unity in a formal way. Specifically, the idea is to create (yet another) "variations game" around the completed version of the TANKS! tutorial. This is related to what I'll be asking the students to do in the course themselves (create variants/perversions of the game according to four specified topics), but I'll want to find my own conceptual framing that will make it worth doing beyond the basic fact of familiarising myself further with Unity as an engine.

I found _Sibilant Snakelikes_ a really successful way to explore the expressivity of the Snake mechanics via remediation, and in particular I like that the process felt at least somewhat rigorous. I had an overall question I was answering, and the design tasks I set myself (the subgames) felt like they forced me to address the question from different angles, hopefully building to some insights into design in that context. I want to do something related to that effectively for Unity itself in this case. That is I want to turn my gaze away from specific design/expression oriented questions toward technical questions. I think.

TANKS! is a nice testbed or experimental "instrument" in that it represents a totally cliched and banal vision of what a videogame is and should be. It's polished visually and with audio, it's designed to be fair, it focuses on accessibility and usability, and so on. There are countless design and implementation decisions evident even during the tutorial sessions that show how "normal" TANKS! is, and I think that's a positive. For one thing, there's nothing wrong with making a solid little game. For another, the fact TANKS! centres around a movement and shooting mechanic feels like something it would be good to explore, and it's something I haven't really worked with before. For one more, TANKS! is premised on the ways in which Unity specifically works to create games, and given how dominant Unity now seems to be in terms of independent game creation, and exploration of that engine is well worthwhile.

My early thought, then, is that TANKS!ES (which cutely reads a bit like TANKSIES) would be focused specifically on the technical affordances of Unity. My first idea around this is that I would go through one of Unity's menu systems (perhaps the Create menu) and attempt to create a variation on TANKS! based on each of the available ideas in that menu. That would yield:

- Empty
- Empty Child (hard to imagine how one would distinguish this from the above?)
- 3D Object
  - Cube
  - Sphere
  - Capsule
  - Cylinder
  - Plane
  - Quad
  - Ragdoll...
  - Terrain
  - Tree
  - Wind Zone
  - 3D text
- 2D Object
  - Sprite
- Light
  - Directional Light
  - Point Light
  - Spotlight
  - Area Light
  - Reflection Probe
  - Light Probe Group
- Audio
  - Audio Source
  - Audio Reverb Zone
- Video
  - Video Player
- UI
  - Text
  - Image
  - Raw Image
  - Button
  - Toggle
  - Slider
  - Scrollbar
  - Dropdown
  - Input Field
  - Canvas
  - Panel
  - Scroll View
  - Event System
- Particle System
- Camera

Now, looking at that list explicitly I'm worried about being able to consistently address each concept. It also illuminates that the 'question' here isn't clear enough. Am I asking what the expressive power of each of these primitive elements of the Unity engine's "cast of characters" is? Am I asking how to reframe the entirety of TANKS! in terms of that single entity? A version of TANKS! where everything is a Sprite? Where everything is an Input Field? Or is it more ambitious in terms of potentials for reframing/reimagining the interactivity of the game? A version of TANKS! where you control all aspects of play with sliders? A version of TANKS! where you move the tanks around using Wind Zones? Is the question what the different parts of the engine "naturally enable"? Some of them interactive, some of them purely visual? Is it interesting to make a version fo the game in which everything is a cube and another in which everything is a sphere?

Do I take each element of the game as a concept to redesign TANKS! around? A sphere becomes a planet that reframes how the tanks navigate? An Input Field leads to a text-input-based version of the game with the players frantically typing in orders to their tanks? An Audio Source frames the game as audio only? Am I on shaky ground if I do something like that, or is this legitimately a kind of design exploration of specific tools provided to me by the program?

Note that the Assets folder has a separate set of possible things to Create:

- Folder
- C# script
- Javascript
- Shader
  - Standard Surface Shader
  - Unlit Shader
  - Image Effect Shader
  - Compute Shader
  - Shader Variant Collection
- Testing
  - EditMode Test C# Script
  - PlayMode Test C# Script
- Scene
- Prefab
- Audio Mixer
- Material
- Lens Flare
- Render Texture
- Lightmap Parameters
- Sprites
  - Square
  - Triangle
  - Diamond
  - Hexagon
  - Circle
  - Polygon
- Animator Controller
- Animation
- Animator Override Controller
- Avatar Mask
- Physic Material
- Physics Material 2D
- GUI Skin
- Custom Font
- Legacy
  - Cubemap

Another exceedingly dry list of possibilities. I wonder to what extent these two lists somehow capture the "heart" of Unity? The other thing that would be part of that heart would be the set of available Components, too. There are many, many of those, some of which recreate some of the above (e.g. an Audio Source is just a Component on a GameObject).

Thinking about my experience with _Sibilant Snakelikes_ it's important not to _ignore_ the target game of TANKS! in this case. You can't just abstractly think about how a Lens Flare might relate to game design, you need to think about how it might relate to game design in the context of TANKS! (A Lens Flare implies distraction and being unable to see properly, to me, which further implies some kind of disadvantage in the context of two tanks trying to kill each other.)

Do I need some extra philosophical/affective/psychological content to this whole thing? As in, should I have a simulataneous project of trying to redesign/rethink TANKS! in terms of commentary/thought about violence in games more generally? Should each redesign/intervention be about "defusing" the original game's cheerful killing? I guess the question here is that if we're talking about using specific engine features we need to use them _in service of a design aim_ and that design aim needs to be grounded in something that isn't just the technical element itself. You need to have _something you're trying to do_ whether it's to "make a fun game" or "convey tragedy" or "tell your life story". How do I chose that second, parallel element?

To what extent am I bound to keep the basic premise of TANKS! intact? Does the resulting game still need to be "two entities try to eliminate each other with projectiles" or am I taking the bones of this things and twisting them any which way? Can I turn it into a Walking Simulator with a single tank as a response to the prompt of "Terrain"?

That idea of each engine element being a "prompt" for design has something to it perhaps. That it's not about some overarching message ("violence is bad") but about responding as a designer/creator to the material at hand. But responding through a pre-existing frame (of TANKS!) rather than starting with nothing at all and trying to make a game "about the Terrain tool in Unity"? TANKS! then serves "simply" as a set of available design moves to be taken/dropped/enhanced/reduce/twisted as needed in order to shape something that is a designerly response to the material being addressed - like "Cube" or "Sphere" or "Custom Font".

A little flash in my mind just now of the level titles simple being the specific menu item selected seems appealing. Like "Physic Material" is the title of a level/game. It comes up in white on a black background. Etc.

(I did have a thought that these interventions could also be seen as potentially _cumulative_. That each intervention based on an engine part could be on or off in any given playing of the game itself. As such they couldn't be total refigurings of the game but instead ideas that alter the original game through their presence. That's quite a different possible direction. Then "Animator Controller" becomes something that, when activated during play, changes the game according to its powers. This reminds me a bit of my idea of creating Pitfalls that were in response to Become a Great Artist in Just 10 Seconds.)

I can tell I'm not entirely comfortable with this project yet. At the highest level of "make a game that uses features of the Unity engine to make variations on a basic Unity tutorial game" the project makes sense and seems to be about the expressive/designerly features of the Unity engine "as a material". But drilling down it's obvious that it's hard-to-impossible to actually _do design_ without other key structuring principles. You can't just illustrate the properties and potentials of the engine-as-material without some additional direction/constraints.

To some extent the idea here is to expose what difference the _fact this game is in Unity_ makes to its composition and possibilities?

One factor at the base of all this is: Pippin learning Unity. A big part of even wanting to take on a project like this is the thought of improving my abilities with this super powerful tool. Even reading the list of "things that can exist" illustrates to me how far off understanding these things I am. There are so many tools that make no sense to me at all, to the point that I'd have to learn a lot just to being to think about how to design with them as the "primary material" in a redesign of TANKS!.

Is "Empty" just a version of the game with no represenation at all? Or is it a version of the game that is empty, with nothing in it? At which point it's kind of just a gag?

If the principles of TANKS! are

- Move skillfully so as not to be hit by enemy shells
- Fire your shells skillfully so as to hit your enemy
- (Observe/evaluate where your enemy is and where you are, and what the terrain looks like to facilitate the above)

Then is the idea that we think about how the materials of Unity can play into this core dynamic? Movement and Shooting? At which point do we come up with ideas such as something I've written down for CART 415 where "light" is reframed as your weapon? Could it be reframes as a form of movement?

If the verbs here are MOVE, SHOOT, EVALUATE (which is starting to get toward stuff written about Donald Norman in terms of affordances and those gulfs of execution and evaluation?) then is the project to find ways in which those verbs can be impacted by the aspects of the engine? At present, for example, there is an emphasis on components of the engine being levered toward making those verbs accessible, usable, fair - but what if we reframe those verbs to prioritise the potential of specific elements of the engine?

There's perhaps something there. But is it just that something like "Point Light" is inspiring in a way that something like Sprites > Hexagon really, really isn't? And isn't it true, by the way, that not every possible engine part makes any sense to choose as an intervention (on its own)? Like "Canvas" on its own does squarely nothing, is invisible, etc.

Well I suppose this has been at least somewhat productive. I need to think more though. And I will.

---

## 2017-12-30 15:55, in which we write some more words trying to find our way to something to hold onto

__What am I even doing?__

Let me say that this is kind of interesting as project because I'm "in The Method" right now without really knowing much of anything about what it is beyond 'variations based on TANKS!'. I guess, to be fair, _Sibilant Snakelikes_ began in much the same way, with only a vague idea of remediation of existing games. Here I have a similarly vague concept of 'thinking about the Unity engine' or something along those lines. So it's not like I haven't been here before. Nonetheless it's uncomfortable and somehow feels different (even if perhaps it isn't).

---

__Conversation with materials?__

One thing that I think this project may represent a chance to try is using Git branches to represent exploratory prototyping? In particular, because I'm not _that_ familiar with Unity as a tool, it may well be the case I need to feel things out with the materials more than I normally would - I can't necessarily 'think in Unity' in the same way I can 'think in Phaser' (or even 'think in Unity+First Person+Architecture'). And indeed the point of this project is, to some extent, a conversation with materials. As such we're kind of talking Reflective Practitioner? I should probably re-read at least my notes on that as a kind of grounding for this project. (Just like I read remediation and metaphor literature for _Sibilant_ right? Ha ha. As in, I didn't do it then so let's not assume I will now.)

But, ha has aside, maybe that idea of a "conversation with materials" is actually a useful structuring principle for this? Above I wrote about the idea of the combination of basic verbs of play (move, shoot, evaluate) and how they might interact with the potential of specific game engine parts (like points lights and UI canvases).

So can I set this up as a kind of triad? (Hi Bart.) Like there's the Designer (me), there's the material (Unity) and there's the... what, conceptual material? (TANKS! design). Triangles. Subject Tool Object?

This is at least feeling a bit like a frame? Then you could have a Git branch that represents a specific attempt at a conversation with specific material properties of Unity. So you open a branch that is about Light (or specifically Point Light?) and then you take the framework of TANK! and you look at it for affordances to introduce (Point) Light in a way that... what? There's a kind of creative/interpretive leap there that feels weird.

Like is it okay to say "well I'm just going to come up with something cool in TANKS! based on this element of the Unity engine"? I guess it's okay so long as the "something cool" is documented through its discovery and reasoning. I need to be able to think through _how_ the material and the design work together.

And what question is being asked and explored here? That's important. Yes you can be having a conversation with the materials, but what are we learning from that - especially given my status as a non-expert in the context of the materials specifically (even if I'm in some sense an expert in design). Look, what if we take a specific example that I've already thought about making in the context of CART 415 (which is another feature in this whole thing) and think about it. Odd because I haven't actually explored this in-engine, but still let's see...

---

__Light, by way of example__

So if I were to take _Light_ as an input/material (for now let's not worry about whether I should think in specific types of light). One idea I have is that the scene is unlit. The shells are replaced by Point Lights (fine with Real Time lighting). When you fire a shell it lands and instead of blowing up it stays there, illuminating the scene where it is. So we're talking about an interaction between SHOOT and LIGHT in this case. We could further imagine an idea that you take damage from light, so if you're within its sphere of illumination you're being damaged (could do this with a Trigger Collider that same dimensions as the sphere of illumination). This creates a relationship between SHOOT and EVALUATION that's different - you can't see your opponent or yourself unless in the light, but if you go into light to figure out where you are, you get damaged and potentially die, creating a trade-off and a potential need to a greater kind of 'kinesthetic awareness' on the part of the player to be able to drive around in the dark.

This idea could be complicated easily by layering more rules. Like the tanks could fire coloured lights such that they're not damaged by their own lights, so they could use them to figure out where they are AND to attack their opponent.

---

__Let there be light?__

But the instant you start thinking that way you have to ask yourself: _what is this about?_ The above idea is clearly an extension of/intervention into the TANKS! design that is inspired by LIGHT. It clearly leads to a related but different form of play. It might even be fun/entertaining. But what is it telling us? Why that specific kind of intervention and not something completely different? Why not Light in terms of dramatic illumination in the style of German Expressionist Cinema, for example? Why one approach and not another?

This raises one question/idea: rather than creating a game that has one version based on one part of the engine, what if you made TANKS!ES: LET THERE BE LIGHT, for example, and made a suite of games that were entirely about using Unity's lighting system to create variations on TANKS!

Again there's a suspicious lack of rigour and, somehow, of intelligence here? But is that somehow okay? What if I just suck it up and say, well, I'm going to make a set of variations of TANKS! all of which use Unity's lighting capacity to create new gameplay affordances and aesthetic possibilities? And I learn what I learn along the way? Still feels pretty loosey goosey? Not much to grab onto there? I'd learn plenty about just implementing different shit in Unity, I might make some semi-entertaining games, but does this _tell me anything about light in Unity_? It's not clear that it does.

If I did use this higher level strategy I'd have

- TANKS!es: Light
- TANKS!es: 3D object
- TANKS!es: 2D object
- TANKS!es: Audio
- TANKS!es: Video
- TANKS!es: UI
- TANKS!es: Particle System
- TANKS!es: Camera

Which is starting to seem like it could be kind of intriguing? Like how to refactor a simple game (TANKS!) by using a specific form of material that a game engine deems _fundamental_ to its ontology. These are the things that exist as kind of first-order entities inside Unity. To then attempt to work with those fundamental materials in order to explore how they could lead to different forms of play is an interesting idea. In this case TANKS! is just a kind of patsy - it's not that important that it's TANKS! specifically (other than it being a kind of Ur game).

It lacks a bit in terms of being TOTALLY FORMAL in a way I'm fond of, but it's no less formal than something like PONGS, which had no objective other than "what small changes can I introduce to Pong in order to make it a different game?". And PONGS was revelatory in a lot of ways. Splitting this out into multiple different games makes the task seem more interesting to me. Rather than having the "one true Point Light" game, we have a whole bunch of different Light games that seek to explore the design affordances of Light, at least in the context of a highly traditional videogame.

Okay this is beginning to sound like something I believe in.

I'm all like, "Hi materials, I'm Pippin. I'd like to get to know you better."

---

__Ugly Piece of Shit Behemoth?__

I think I'll start with Light.

I'm now realising I need separate repos for each of these games? DO I? Or do w... yes, ... well...

No maybe I don't unless I'm worried about it becoming gargantuan? Technically all these approaches use the same underlying code and assets (except 3D object which will use others presumably). So I could build them all in the same project but then create separate executable RELEASES which I release over time.

I'm kind of stressed out about file management with Unity after _v r 3_ became such an ugly piece of shit behemoth.

In my dreams this whole thing works because I'm ultimately building on top of TANKS! and TANKS! on its own is something like 187MB as a project, which is not by any stretch of the imagination overly enormous. And actually somehow SOMEHOW 76MB of that is just in the lighting for a single scene? Raises the question of whether scene lighting is going to be horrible. BUT if I switch entirely to realtime lighting that becomes a non issue? But these are the kinds of questions I think I need to ask as practicalities.

Note that this isn't in terms of just making the game in general, because who really cares how large it gets. These are questions that _The Method_ requires me to ask. Because I need to be able to make the source of the thing available. Not so much for open sourcing (though that's a nice thing to think and care about) but because I need the commit history and for that to work the whole thing has to fit online properly. And therefore the repo needs to be under 2GB or so. Now obviously that's not a problem here, but I end up concerned about the repo being svelte or something. Haha. Harharhar. har.

Okay so there's a boring step at the start which is creating the minimal project that successfully represents the Unity Tanks Tutorial final outcome with the fewest possible files in it. And from there I can being with Git branches for each separate approach (e.g. Point light shells or whatever) and then merge them as successful when they're not (I guess I only merge when their scene 100% works?). Have to be careful about prefabs and so on and not changing them just for a single version - if I seriously need a prefab to change I should create a new one.

Those sorts of emerging 'rules' for development are part of this whole thing and are important. The desire to kind of maintain the purity of the initial project is important. As in, ideally if I'm making a project out of Light then I should only really be changing things related to light (e.g. adding lights, changing the overall lighting, changing scripting in relation to lighting, etc.). That's quite a nice constraint for me really and should make the rules of design a little clearer and the 'conversation with materials' a little easier to hear. If I may. I may.

Alright kid, I think you could start this game. And if you start this game you're effectively preparing for CART 415 because talking about this could actually end up being the main form of lecturing for me personally and my main contribution to discussion. I guess I don't know if I'll manage to go at at their pace? That's a different concern though. That's fine. But this does make me notice that I'll need a separate Unity project in which I can build versions of TANKS! in relation to weekly discussions. They'll be significantly more hacky that what I attempt to produce for my releasable version.

---

__Titling?__

TANKS!ES is the base name. I think currently that it makes the most sense to release differnet suites of variations as completely separate builds, rather than trying to release one megabuild that I update over time with 'DLC'. So

- TANKS!ES: LET THERE BE LIGHT! (LIGHT)

? If I want to have kind of comedy titles? Better than the boring alternative of just literally having the Unity Create Menu title. Yeah. So then...

- TANKS!ES: (SOUND)
- TANKS!ES: (3D OBJECT)
- TANKS!ES: (2D OBJECT)
- TANKS!ES: I AM CAMERA! (CAMERA)
- TANKS!ES: (UI)
- TANKS!ES: (PARTICLE SYSTEM)
- TANKS!ES: (VIDEO)

Actually as I try to come up with comedy names I'm kind of fucking failing and I suddenly wonder if the boring alternative is better?

- TANKS!ES: CREATE > LIGHT

Just straight up referencing the literal Unity Materials in question? Pluralise?

- TANKS!ES: LIGHTS
- TANKS!ES: CAMERAS
- TANKS!ES: AUDIOS < that kind of sucks
- TANKS!ES: USER INTERFACES
- TANKS!ES: 2D OBJECTS
- TANKS!ES: PARTICLE SYSTEMS

It mostly works okay. "AUDIOS" sucks. Bleah.

---

__How much is enough?__

Question: how many variations do you need to consider one of these games done? Do I set a hard limit to reach in every single one, like 10? Do I just "feel it" and the different things have different numbers of engagements? I think the latter is probably more fair. But maybe a minimum to avoid having a single 'variation'? Need at least, say, five versions in order to be able to see some kind of conversation between versions and discern some kind of ... knowledge-thing... from them... oh god writing.

Let's say (for now) a minimum of 5, no maximum.

---

__How will design proceed?__

One nice thing here is that because I legitimately don't know so, so much about Unity, I'm going to need to really do the conversation with materials thing more fully and immediately than usual. Normally there's of course a conversation with Phaser as I work out finer points of design via development, but generally speaking I can "think in Phaser" as I design such that I can write a bunch of design ideas based on knowing the kind of thing I can achieve. Here that's not really true, so it's likely a significant amount of the design process is going to be

- Sitting in the engine trying stuff out
- Reading the actual documentation of the Unity elements seeing what's possible (especially in terms of the scriptable properties of these things)
- Probably looking up what other people have done in terms of those elements

Honestly I'm quite excited by this project at this point. I think it has real merit as an exploration of the engine as material and I think it's experimental form is pretty legitimate.

---

__Next steps__

- Create minimal version of the TANKS! project (useful for CART 415 too)
- Set the repo ... well it's already in motion so that's fine
- Start playing around (perhaps by making that first version of the game)

I suspect that actually building out a light-based version of the game is going to throw me back into some interesting/trouble considerations of the actual underlying concept here, so I'll look forward to that potential agony when it comes.

---

## 2017-12-31 10:10, in which I've officially created the base Unity project with TANKS! in it and I think about how even that was surprisingly stressful

Okay, so I bit the bullet and created the base version of the game. That is, it's the Unity TANKS! tutorial CompleteGame setup. I deleted all the stuff that was the incomplete versions from the setup so I didn't commit them as they're not of interest in this context. But also...

__LightingData__

One of the things that stresses me out with Unity + Git is the size of the projects. I don't know if it's a stupid worry (it might be), but I fret that the whole thing will become massive and unmanageable and eventually I won't be able to upload it anymore. Now, TANKS!ES isn't likely to fit that bill I don't think? There's aren't masses of assets to put into the game, which are the big space-takers - though there will inevitably be a bunch of audio and 3D and 2D assets that will have to go in I guess... but presumably not maaaaaaassive? Well I suppose that's a question that will come with time.

When I was checking the actual size of the folder for the game I ended up sleuthing around to see what was big. And one of the big things is the LightingData for the CompletedGame scene. Initially I felt like this was unnecessary/redundant because the game uses Realtime Lighting. So I deleted it thinking it made no difference. But of course when I played the game it was a bit darker now, so clearly the LightingData was for something (I mean, it's kind of obvious that it would be). So I looked up LightingData a bit and found that because the game uses Realtime Precomputed GI, if you want precomputed GI you still have to Generate Lighting and therefore generate a (large-ish) LightingData file. Given that I'm going to end up with a bunch of scenes in this project (like as many as 60+???) it seemed like that could get out of hand quickly... like 1GB of lighting data or something? There's another part of me that wonders whether Unity can tell if you have duplicate or related lighting data and therefore won't actually recompute it for scenes where it's not relevant? But any changes to the 3D world and any changes to the lighting would presumably necessitate distinct LightingData files, so it could still be big.

My solution for now has been to delete the LightingData and to rely entirely on Realtime light, no precomputation. It may well turn out there are major reasons _not_ to do that, but the advantage here is that if it's a problem I can just generate the lighting and it will be okay. The big risk seems to be around expensive computation during play that could create lag, so I'll just monitor that as I go along. I'm also perfectly willing to believe I'll see some weird fucked up lighting because of this... and again, I'll deal with that when it comes to me.

This _isn't_ especially interesting in terms of design right now, but it's a good illustration of the complexities of learning a new system, and the complexities of the many interlocking parts involved in a project like this... from Git to GitHub to Unity to LightingData and so on. Have to be able to hold it all in your head to some extent _from the beginning_ so as to make decisions that don't fuck you over later on. So, I'm trying mom.

__CART 415 and project organisation__

This project is intimately related to my CART 415 course this year in that I'm asking the students to pursue a similar kind of experimental exploration of the Unity engine in the context of the TANKS! tutorial game. I'm not asking them to do it in the same way or spirit as me and I'm not asking them to document to the insane level I'm favouring here, but TANKS! in Unity is going to be our core object of study.

To that end I initially duplicated my TANKS!ES project folder to have a version that I'd do CART 415-related manipulations in, but now I'm wondering about that. Given that the CART 415 project and discussion is around _exactly what I'm doing for TANKS!ES_, would it not make sense to do my explorations of ideas for CART 415 _in the TANKS!ES_ project. Otherwise I'm effectively splitting the same thinking and investigations artificially in two, and in terms of The Method, that seems like it could be problematic. There's no real distinction between me making exploratory versions of TANKS! to show and discuss with the class and me making "proper" versions of TANKS! that will form the games/levels of TANKS!ES, right?

I guess my only concern is about a kind of profusion of files and mess in the project that could get out of hand, but perhaps that can just be managed by being careful with folder structures. Notably it would make sense for me to separate out Prefabs, Scripts, Scenes etc. for the different iterations of TANKS!ES. And in terms of CART 415 the four projects are basically versions of TANKS!ES I'm thinking about anyway... "Lights, Camera" correspond to two of my versions, "Sound" corresponds to one, "Space and substance" corresponds (I guess) to "3D Objects" and "Interface" corresponds to UI (along with some other scripting). I guess the biggest difference I see in there is just that I'm intepreting "Interface" to include controls for CART 415, but I don't intend to do any of that in TANKS!ES (it's not implied by the Create menu I don't think).

So I guess my thought is that every new Scene is a _branch_ in the repository (so I desperately have to fucking remember to actually create those branches oh my god). And this would go for experiments to show the class as well as more designed ideas to implement for TANKS!ES proper. And they get merged into the main project when they're done (or done enough to be considered a specific part of the project), or never merged if they're not useful for whatever reason. (It would also be possible to do work that I don't actually want in the project in branches that I could switch to with SourceTree during class?)

Or another idea here is that CART 415 experiments are _perpetually_ in a CART 415 branch of the project, and that they then sometimes no doubt feed into branches that are for actual games to build? I don't actually know what a good structure is here. The experimentation for CART 415 seems like it's reflective of a specific level of development for TANKS!ES, more feeling your way, trying out cheap tricks that might be developed further (because obviously week to week I'm not going to have time to flesh out all these possibilities - I can only really attempt things that are relatively simple).

So should there be an 'explorations' branch from the beginning that contains all of the exploration stuff, and then other named branches would be specifically for versions of the game I'm looking to merge into the main project? That kind of makes sense? Definitely going to need to use SourceTree from here on. Fine. I will. (It's better for The Method anyway in terms of the ability to quickly view specific commits.)

Yeah okay, so there thing would look like (oh wait I think maybe an explorations for each subgame makes sense to keep them a bit more organised?). The explorations branches would _never be merged_. The subgames branches would be merged when they were done (enough) to become part of the master (not clear to me when that moment is, but I guess I'll feel it out). So the branches are...

- master (the project itself)

- light-explorations
- camera-explorations
- ...

- light-darkroom-sex-tanks (or whatever, I mean that's a hilarious idea though, whoa, but this would be an actual version of a game for the light collection - I'd use the prefix just to be organised)
- ...

This is all sounding kind of daunting and huge as a project at this point, but I need to remember that actual individual games for the collections are _not_ meant to be that insanely big and details.

__Ready, player one?__

With that, I suspect I'm ready to actually begin on this beautiful journey and just start seeing what happens. At a certain point you do have to just Let Go Let God and suffer the consequences. There's no question I'll have calculated badly wrong about various of the ideas here and that certain aspects of the project will be a nightmare. A main guiding light here, weirdly, is just being able to track and report on those failures I expect to have. More than anything I just don't want the repo to get so fucked up that it's no longer possible to view it and understand what's happening.

One great thing here is that I'm introducing an extra level of detail with the branching which I'm hopeful about (as well as all the Unity learnin' obviously). This will be a chance to see how Baby's First Branching relates to the The Method world. We all have an assumption it's a positive, but nobody has really tackled it in a project so, here I am, on the front lines, stepping on mines. For you, the viewer.

That's it. I've written inordinate amounts already about this game I haven't started making, but I think I've written myself into a place of at least understanding what's ahead of me and what I'm looking to achieve. Hi. It's me. Your son.

---

# 2018-01-01 18:32, in which I write what I imagine to be a post for my site summarising this new project

(Posted.)

## New Project: TANKS!ES

The New Year has begun and I'm thinking through the new game project that's going to occupy me for the next little while. For me, it represents an interesting constellation of concerns that manage to tie together my teaching and my research and multiple levels, so that's fun?

So, the game (or rather, the overall series, as this will be a series work) is called _TANKS!ES_. As you might imagine from the titling, it's me taking on another variations-oriented project. The minimal description of the project is that I'll be making variations of the game that is the result of Unity's excellent [TANKS! tutorial game](https://unity3d.com/learn/tutorials/s/tanks-tutorial). I've personally done that tutorial about three or four times now because I find it really helpful in terms of a sensible Unity workflow and seeing a decent survey of how Unity works. In the case of _TANKS!ES_, of course, it gets a bit more complicated. There are a number of streams of thought coming together for this project:

__Formal variations__. I find the process of working through distinct variations on a game to be a hugely generative and informative way to think about videogame design and videogame composition and videogame aesthetics and so on. As I've made more and more variations, I've tended to want more serious formal constraints on the process and I think in general having 'rules' (like a specific game I'm remediating in _[Sibilant Snakelikes](https://pippinbarr.github.io/sibilant-snakelikes/)_, say) leads to a more interesting project that can be thought about more deeply. In the case of _TANKS!ES_ the formal variations are based around the Unity engine itself, as that's my subject of experimentation here. Specifically, I'm going to create a series of collections of variations based on the top level of Unity's _GameObject_ menu. That is (excluding Empty Object and Empty Child for now) 3D Object, 2D Object, Light, Audio, Video, UI, Particle System, Camera. The idea will be to create variations on the _TANKS!_ tutorial game that respond to the implications and possibilities of each of those fundamental ontological categories in Unity. (Obviously I could talk about this at greater length, but that will do for now.)

__CART 415__. This semester I'm teaching my Game Studio course in my department at Concordia University. Year to year I've never completely settled on a way to teach the course other than knowing I want it to be an approach to experimental game design for the students. In the past I've perhaps pushed too hard on experimental being kind of aggressively obtuse/difficult/unfun, I guess because my work can trend that way. This time through I want experimental to be about the process and way of thinking. As such, my daring ploy here is that the students will work on projects related to _TANKS!ES_ - they'll take on that same challenge of responding to the engine and thinking creatively with the "materials" that Unity provides. This will give us an opportunity to really discuss the engine, game design in conversation with technology, related references, and so on. I'm quite looking forward to it.

__The Method__. I've written before about the fact that I'm trying to develop a rigorous method for process documentation and analysis in the context of game design that could stand up to scholarly scrutiny. That's hopefully-soon-to-be-funded project called [Games as Research](http://gamesasresearch.com/) I'm working on with Rilla Khaled and Jonathan Lessard in my department, and especially in conjunction with our work in the [Technoculture, Art, and Games (TAG) Lab](http://tag.hexagram.ca/). _[Sibilant Snakelikes](https://github.com/pippinbarr/sibilant-snakelikes)_, my most recent game, was an attempt to grapple really seriously with some of the techniques we're thinking about for the method - most notably a process journal (which I've been doing for a while), but also a more formal and detailed approach to writing Git commit messages that tries to explore design decisions in conjunction with their technical implementation. For _TANKS!ES_ my plan is to take the method a step further by thinking through how Git _branches_ can be intelligently used to reflect process and design. I only have early ideas for how I'm actually going to tackle this, but it should be an adventure.

It's kind of weird feeling that there's this quite substantial apparatus (The Method) and co-design (the class) going on with this project, but that's also what will hopefully make it an interesting thing to pursue. Because of the scale here I'm not really sure how long it's going to take to work through all the GameObject menu elements. It may be that I release one (I'm thinking I'll start with _TANKS!ES: Light_) and then take a break to make something else to return to it. We'll see.

Anyway, that's the current project. The [TANKS!ES GitHub repository](https://github.com/pippinbarr/tankses) is public and live and includes an already rather wordy [process journal](https://github.com/pippinbarr/tankses/blob/master/Process/README.md) if you want to immerse yourself in my early concerns about the direction of the project and its relationship to method and teaching.

See you on the other side.

---

# 2018-01-02 09:24, in which I fret some more about the principles of design for this project

I've contemplated some vague images in my mind of versions of the game for Light for example

- Rather than being damaged by light, you fire lights to illuminate the world and understand it?
- You fire pointlights that stay on the ground and if you drive through them the light sticks to you (either the point light or even changing emission of your tank's material?) - I guess this is 'just' a representation of damage?

Even in this brief flirtation with other design possibilities I'm running into a formal issue. Which the question of whether the underlying game should be kept (relatively) consistent or not. Like, TANKS! is pretty unavoidably about killing your opponent with projectiles, right? To what extent is it okay for my variations to deny that basic principle? As earlier, the verbs here are move, shoot, evaluate - am I honour bound to think about my variations/interventions in those terms? Can I _negate_ one or more of them in a design?

This speaks to a possibly more grounded question around the "materials" aspect of all this.

If the idea here is to take a _specific material_ like Light and intervene in and with it to create a variation, should I be aiming to _only_ intervene in and with that material? Like, in the Light versions of the game, am I only working with gameobjects that are Lights, the Lighting view in the Inspector, and Lighting-relevant API code in scripts? That's a very striking limitation and it's pretty appealing in terms of answering questions... but does it end up being so restrictive that you can't do something "interesting"?

And what is "interesting" anyway? The point of the project is about a conversation with materials. What if they're boring conversational partners? What if they don't want to talk to me? Ha ha. But seriously...

Re: the whole question of the Tank Ur-Game being about shooting... well, one thing we could say in the context of an engine-oriented take on this is that we're really talking about moving objects, projectiles, and reactions to those projectiles. As such it's not necessarily the case that we have to talk about destruction/death/killing. A game of catch or ultimate frisbee or basketball has the same principle ideas. At close range you can even think about projectiles as simply _giving_ something to someone else.

BUUUUUUT those kinds of potential changes could easily involve changes to code _not_ directly related to the material in question.

So, the question is about the kind of conversation we can have perhaps. Is it purely restricted to the language of the specific material, or is it about the larger conceptual space that the material allows us to think about?

But, devil's advocate, is there something cool about keeping the basic principles of the game (projectiles unto death) stable? It's a funny fuck you to my personal preferences in design?

More on this later.

---

# 2018-01-02 13:00, in which more thinking about the implications of GameObject-Oriented Design resulting in an acceptance of the most constrained version of the project

The appeal of being locked into making changes that literally only touch on the GameObject in question is that it is a very, very clear constraint that, in turn, makes the experimental quality of the project semi-rigorous. The project becomes a work about the affordances of _only that part of the engine_ (in conversation with the specific setup that _TANKS!_ represents). It allows me to be clear about what I can and can't do as a designer and maker in this space (it defines the space to a large extent).

_But_ that level of constraint, and particularly not being able to shift the meaning of the underlying game (tanks killing each other) means that a great deal of potential expressive range would be lost. Lighting, for example, has a huge amount of affective potential, but some of that affective potential exists specifically in relation to other aesthetic forms. For example, light reveals information - but the _kind of information revealed_ has a huge impact on the experience of it. If we're strict, the main things light can reveal in _TANKS!_ are the tanks themselves (relevant to knowing where you and your enemy area, making it more or less difficult to shoot them and the environment (which is a set tableau of a desert-y environment with oil derricks and non-descript buildings). "Revealing information" as a quality of light would presumably be significantly more interesting if you could _choose the information itself_.

So by way of example, if you wanted to create some kind of narrative property you might want to write things on the environment which can then be illuminated in some way by the tanks (whether through headlights or launched shell-lights or something else), say with UI Text objects. But in the "strict interpretation" of this project, you couldn't really do that because UI Text is not a Unity GameObject in the Light category. Similarly you couldn't change the architecture of the level to be more supportive of German Expressionist lighting because 3D Object is not the topic here.

There's a pretty clear sense in which restricting yourself to a single GameObject in the ontology of the engine ties you to highly limited game design. I mean, one of the much touted things about game design/making is that it's an amalgam of all these different disciplines and ideas and that they work in concert. By only working with Light and Light Alone you can't actually explore all the possibilities that Light affords in the context of game design.

On the other hand, if I allow myself to "start with Light" or "focus on Light" and then draw in other redesign/reimplementation ideas on top of the base game, how rigorous can the project really be? It starts to look a bit too much me just doing whatever? How would I formally tie the design to the materials once the materials become highly varied?

Could be that the division into Unity's ontological categories is just a weird division? _Get X Avoid Y_ was a rigorous game in the sense that I _only_ worked with the visual qualities of the game (along with the resulting physical/gameplay qualities of those visuals). But that's a different kind of dimension to what I'm working with here. Unity's ontological entities - Light, Camera, Particle System, and so specific in a lot of ways that they might be less expressive that you might want?

I do have a sneaking suspicion here that I'm a) just wasting time because I'm scared to start (almost certainly true) and b) not giving myself enough credit in terms of ability to be creative within such tight constraints and c) getting too attached to the idea of making "good games" in this mode, as opposed to treating it as a form of experimentation.

So a reminder: as ever, this work doesn't have to be "good" in a universal sense. The _project_ is good and important, the games may or may not be.

All that is to say that I think I begin with the most constrained version of this idea. Only Light. And if it turns out to suck too much, I will learn from that and expand, abandon, or complete the project as perceived necessary.

---

# 2018-01-02 17:40, in which Pippin responds to the experience of using his first branch to create a first (minimal) variation

Okay. So that was pretty stressful as it involved on taking on many levels and aspects of the project all at once. On the plus side I'm still here and to some extent conquered a number of issues. On the minus side it didn't leave me feeling all that excited about the overall project. Hopefully that will pass. So let's consider what happened (bearing in mind there's an entry in the commit for that version in its branch - `experiments-light`)

__Branching__. So, I did my first ever intentional branch in a Git project ever (lame, I know, but here we are). I named it `experiments-light` to reflect the idea it will contain general experimentation with lights in Unity in a series of scenes. The idea is that this will _not_ be integrated into the master because it's pure experimentation. It worked in the sense that the branch now exists and I committed to it.

__Branching and the journal__. Issue: The process journal is project wide and so should be branch-agnostic. As such I probably _always need to commit it to the `master`_ which is going to be a shitter to remember. Maybe the fact I'll have to switch branches semi-constantly will get me real comfortable with brances? That would be nice. Just for practice, I'm going to make sure I save this text and switch the project back to `master` to make sure I commit this in the right place (and to see what happens to this file when I switch...) Okay well I managed to do it so that there seem to be no major disaster. I guess a weird thing is just that each branch will just have a process journal frozen at the time the branch started. Can I merge across single files? Probably? Do I want to? It sounds irritating. Ah shit. Also, the branch thing feels genuinely scary. All this 1 commit behind blah blah blah ugh. Anyway, for now let's just assume I commit process entries to `master` and leave it at that. Partial merges of one file sound... stupid.

__Prefabs and variations__. Working with prefabs went pretty smoothly - I was able to duplicate the tank prefab, repopulate its data, and then add elements to it to change the game (spotlights for headlights). I was able to change the lighting settings for the scene. That was all fine.

__Scripts and variations__. As per the commit in `experiments-light` it was quite a mission to get established with how to modify the game, especially in terms of scripts. I got into trouble when I tried to add controls for the tanks because I was initially just duplicating the TankMovement script entirely and trying to edit it. But then you end up with a different class name HeadlightsTankMovement which then isn't referenced in any of the other scripts. Shit. I eventually worked out that a fairly clear way to work is to make the main original scripts subclassable (making the various methods `protected virtual` so they can be overridden). That meant I could create my HeadlightsTankMovement as an extension of TankMovement and polymorphism kept everything happy without major work from me. It lead to a fairly clear script, too, which is pleasing. An alternative would have been a brand new script, but that then would have to have been integrated into the GameManager and so on, so I think it may end up cleaner subclassing the scripts that already exist? This felt like quite major and frightening programming philosophy to have to dive into so fast. I should probably congratulate myself on finding _any_ solution, let alone a decent-seeming one moving forward.

__More Git__. Definitely genuinely afraid I'll lose a bunch of work at some point by switching branches expecting it to keep track of files I was working on and then finding out it stomps them somehow. I guess that will just have to happen to me for me to experience it. Also noticed/remembered I have git integration in Atom meaning I could commit from here. I think I'll stick with SourceTree for now.

__Design?__. The big sad face here is that I didn't really enjoy what I was doing as I made the variation. I guess it's just a boring variation - headlights you can turn on and off. Fair enough, it sucks. And if fact you get basically all the information (about it being boring) just by having the headlights at all (turning them on and off didn't add that much - except stealth I guess?). My fear is that I'll be limited to these sorts of hyper-minimalist interventions into the original game and that because the original game is still there and is, frankly, dull - tank shoots tank - it won't be easy/possible to make interventions I think are interesting. So perhaps the fear is I might learn a _lot_ about managing this project, but then find the design implication uninspiring? This comes back to the question of rigour... if I can only work with light (which I adhered to in this first experiment - only added lights to the prefab and light-oriented scripting to the scripts) I won't have enough expressive range. THAT said, I have to keep trying and fucking around. Disco Tank? Spooky Ghost Tank ala Mario Party? Day and Night Tank? Blah blah blah? I mean, they all sound a bit boring too...

__Design?!__ It might be the case that I need to go back to the drawing board a tiny bit just to remind myself and extend on my thinking about why this project is interesting in the first place. Formal experimentation is fine and good _so long as it leads to interesting work_. A dry stick-up-my-ass set of variations that one nods at and says "yes that is a variation" will not sustain me.

And commit.

---

# 2018-01-03 11:11, in which Pippin sits in a café (Odessa) to reflect some more on yesterday and the future of this game, gets into puritanism versus a broader mandate, makes progress, grapples, needs a manifesto

__Well, I.__ Reread yesterday's post-branch entry. Sitting here a little further removed I'm pretty pleased with the technical elements of the work that I managed to get done. (As ever there's a non-zero possibility it won't work out longer term.) It feels like I have a relatively strong grip on what it takes to create new variations of the underlying game via duplicating its Scene and then working with new Prefabs, Scripts, Scene contents in order to make a new version of the game. It's an unusual-feeling way to work because I'm constantly interacting with and dancing around someone else (at least well-written!) code and structures. As a material it definitely _feels_ like something... it has ridges and spikes and smooth patches and satisfying patterns and so forth. Still learning to talk to it though. Thank god its so simple (comparatively).

__CART 415__. How will the students find working with this level of prefab, code, etc.? I've found it pretty intuitive and straightforward, but I imagine it could be a stretch for those of them who are zero-coding (not that they should be, but such people exist). At a bare minimum going through the full tutorial solo and fiddling with it is a great experience for them all to have - kind of can't get it wrong, get to see kind of every aspect of a simple Unity project including good workflow. And then after that the teams can split responsibilities as they see fit, bearing in mind everyone has to design and think about the specific challenge. (Just like I do.)

__Design...__. I'm still left with this issue of how unfun it was to think of and create the headlights variation. Part of that is just the unfunness of the base concept (it's obvious, it's easy to implement, it does change the game but in a totally minimal and predictable way). But part of it feels like it might come down to the Rigour Layer of this project around _only Light_. Most centrally, it seems like Light + different models, say, would potentially be a lot more interesting?

__TANKS! + Light__. It's worth thinking about the game's _current_ relationship to light, right? Basically _TANKS!_ is designed with the idea of light as a totally functional, usability-oriented quality. The overall (ambient and directional) lighting of the scene is chiefly to make sure you can see the tanks and the environment. Yes the shadows look nice etc., but the lighting is all about legibility. The only other light in the game is the point light on the shells which, again, is all about being able to see where shells are a little more clearly. Usability + Light. Functional lighting. Boring lighting. (At this level anyway - it's clear that functional lighting can be pretty fascinating - e.g. Robert's writing about it, that other guy - but with a game this simple it doesn't have much of a function?)

__Light as material__. Obviously I probably just need to play some more before I make grand proclamations, but _only changing Light_ feels like it might be boring and non-expressive. I guess perhaps the key here (as with any of the entities in the ontology) is that if you only interact with a specific entity like Light, it's only ever a small part of the overall game. The result of that is that whatever changes you make, the _overwhelming nature of the game is still the same_. If you turn the lights off it's still _TANKS!_ but without lights. If you rotate the directional light (which I'll do today) it's still just _TANKS!_ with a day/night cycle. Those are perfectly fair interventions and they do alter how that game plays (with light the major implication is about visibility obviously), but they don't really make it into a different game.

__What about that light-shell thing though?__ One of the more complex Light idea I'd had was that you shoot lights, they land and gradually illuminate the landscape, and if you cross into a light that's landed (or just your opponent's light) you are damaged and eventually die. So shooting with shells is replaced by kind of proximity light mines or something. That's pretty much still just a Light intervention, but note that it _isn't_ pure - you still have to significantly modify the behaviour of a shell so that when it hits the ground it stops instead of exploding. That's _not_ anything to do with Light APIs or Lights in the scene per se, it's to do with the physics of the game. And that's a really _simple_ intervention that already "impure".

__Fuck puritanism?__ Okay look. There's something really appealing about being able to say that the methodology for this project is really strict and therefore kind of pure. The idea that you only intervene in the scene/code according to the specific ontological entity of focus gives you a very simple way to figure out what is a legitimate approach and it certainly will tell you something about that ontological entity's impact on the game (and development) experience. But if part of that is that you end up with ultimately uninteresting games that all basically feel like "oh it's just TANKS! again" then is it worthwhile? Another approach would be to say that each variation must _begin from_ and _care most about_ the ontological entity in question. So you start with Light and you only make changes that are explicitly about your focus on Light's relationship to the underlying game. But you don't restrict yourself to only manipulating the material of Light (though obviously it will be a key material). That means you're allowed to change the physics of a shell because it's about how Light behaves in the scene. You would be allowed to, say, change the object composition of the scene to the extent you're interested in create specific shadows. So long as the variation represents an _investigation into Light_ or a _conversation with Light_ you can use a larger vocabulary of words?

__On the other hand___. A respond, though, might be that one should _keep_ the puritanism because if you think about a game like _PONGS_, it generally speaking involved intensely minimalist interventions? But even then those interventions spanned multiple elements of design? They had different UI, visuals, physics behaviours, numbers of entities. In short they used the _entire language of the game_ to explore a _concept about the game_ (a what if, in that case, not anchored to the specifics of the engine or the game itself). Clearly I'm talking myself out of puritanism.

__What am I trying to get out of this?__ Another way to think about all this is to ask what the actual investigation here is - what do I want to find out and experience through the creation of this project? (And actually this is the point where I should write a first manifesto now I think of it. I will.) The idea behind the project at base is to be able to explore Unity. There are a few of reasons for that

- Unity is a fundamental material in videogame creation these days (especially in Indie), it needs to be closely examined and this is a way to engage with that
- Working with the base ontology of a game engine is inherently an interesting thing to claim to be doing regardless of how it turns out (though it could be boring to do obviously)
- I'm wanting to explore The Method further particularly through Git branches
- I'm interested in the idea of the Reflective Practitioner in terms of very explicit 'conversation with materials' and how that's reflected in the material of Unity
- I want to learn Unity better because it's cool and I will be a cool person if I know it

The most intellectually respectable element in this is to do with the "conversation with materials". That that's a way of thinking about the idea of design. Unity is a material. It has submaterials (it even has a thing called a Material for that matter). The ontology in the GameObject menu is a very strict and specific way of regarding a set of Unity's materials that gives a shape to a project.

I had been phrasing this in my mind as being that a specific _TANKS!ES_ collection like Light would mean I was having a "conversation with the Light entity of Unity". That is I would not just be thinking about light but _only talking to Light_. Hence the idea of the hard restrictions on the modifications allowable to _TANKS!_.

But another way to think about this is to say that the GameObject ontology is the _subject of conversation_, while my conversational partner is _Unity itself_. Thus I use the _material of Unity_ to talk and think about a specific submaterial like _Light_. Naturally to think about Light you will likely end up particularly focused on the Light entity in the game, but it's quite possible to think about the nature of Light in Unity by having an absence of Light for example. (Though in that case, assuming you replace Light with Audio, you're veering into a conversation with/about another ontological entity.)

Importantly this approach would free me about to shape the _whole game_ toward the conversational topic (some idea about _Light_ in our current example). It would still be _TANKS!_ beneath, but changed sufficiently that it is more clear what we are trying to think about and address _about Light_. If you need to have no sound, you kill all the sound to better think about Light. And so forth. If you need to have no renderers and only shadows, you do that, because it's about the quality of light.

I'm relatively convinced by this argument. It seems less rigid and more likely to yield work that is capable of being interesting to a player, too. (And, again, if the game is fun at the end, fine fine, but I follow my heart and mind down whatever paths the material shows me.)

__Size small__. I need to remind myself here that it is 100% acceptable that some of these variations are _insanely minimal_. Just switching off all the lights and saying "play that, sucker" is a fine thing to include in the release of this game. It doesn't have to be the case that each variation is epic and changes everything about the game, I just need the _freedom_ to do that if it makes my point (and I need thst freedom to _find_ my point most likely).

__Original included__. The above makes me realise, just by the way, that I should definitely include the original game each time so that people have the point of comparison. Given that each variation is in conversation with that original, it's crucial to be able to look at it as a player and think about what's different.

__Many__. If I want to have a bunch of tiny trivial changes (like, everything's emissive, no lights, headlights, day/night, blah blah) then they can go in there, it's fine. So long as it feels like they make some sort of point and represent something worth experiencing about Unity, go for it.

__Pretty__. And remember that I'm allowed to have purely _aesthetic_ versions. Not every variation has to be some kind of mental masterpiece. Maybe it just looks rad.

__Voluble__. Jesus Christ I'm writing a lot. Too much? This is like a ridiculous amount of words about a game I've barely started. [But I'm grappling, I'm grappling. I'm grap-grap-grappling. I'm grap-grap-grap-grap-grappity-grappling](https://www.youtube.com/watch?v=aR8qtxts1jY).

Aaaand commit.

---

# 2018-01-03 18:18, in which I lay in bed trying to think my way out of my concern for the project, aka. NOTES FROM A DARK ROOM



```
Light is emotional. Dim. Stark.
You can strip the environment and models and sounds and the “pure game” to build back up for light.
Ideas are a dime a dozen.
Part of the conversation with materials takes place in your head.
The tool itself can be used for deeper inquiry to find out what something feels like.
Brainstorming ideas is important. Process your thoughts.
Examine the atomic structure of the game's design and implementation.
Examine the specifics of your material of inquiry - what are the available qualities of light?
Light as weapon. Light as movement. Light as evaluation. The negation of these.
The game played out on a plane. Free from the oppression of its graphics.
The game played without a floor.
Have ideas without the engine in your face.
Have ideas that don’t LOOK LIKE the game.
Slow tanks in a dimly lit environment. Agonizingly slow. Narrative as the shells arc through air.
Fuck that music.
Emotion. An emotional examination of the tanks. Not jaunty.
Controlling a spotlight to play hide and seek.
Rejecting the premise.
Let your mind voyage more.
Play with cameras instead if you want to.
Perhaps light is less easy a starting point than you had imagined.
Overly functional lighting - each relevant element with its spotlight.
Reacting to higher level ideas about light, not fitting it in to the obvious slots of THIS GAME.
Light and Camera are intimately related. Can’t have one without the other.
Light the level post war, destroyed tanks unable to move. (Or is that 3D objects?)
Drift.
Rage rage against the dying of the light.
“They’re shooting at the lights”
I’m going to need to take done serious artistic license to be happy. So be it.
Two tanks in front of a video of driving.
Strobe.
Disco ball.
Two tanks walking toward the light.
Shadows without objects.
Hunted by the light, cowering in the shadows. What we do in the shadows.
Being the light.
Light the revealer.
Your torch battery dying.
The light dying or becoming unbearable.
Tanks fighting on the edge of the nuclear apocalypse. A high pitched whining.
Black and white.
NON FUNCTIONAL LIGHT
```

Those are the notes I wrote into my phone in a state of ennui verging on despair. Such is design. And important element of this form was the impetus toward poetry simply because of line length and the difficulty of typing fast on the phone keyboard.

There are ideas in there. And importantly there are strategies in there.

I need to do a "proper" brainstorm where I
- Think about the affordances of the game (what is is made of conceptually?)
- Think about the affordances of the ontology (what is Light made of, literally?)
- Think about the _connotations_ of the ontology (what is Light for in games, what is it for in Life?)
- Free myself to imagine scenes, plays, cinematic moments, as well as games

Perhaps an approach to the poetry of this might actually be to create works inspired by Light that draw from, begin in TANKS! but may only fleetingly reference it. TANKS! is perhaps visible (in the movement or a sound or a model or an activity) but not dominant?

So that big ol' brainstorm. Tomorrow. Tomorrow my friend. Tomorrow. I will do it, and I will produce some new aesthetic prototypes.

Thought for the manifesto: need to say something about expressive uses of the ontology. Rather than game design uses of the ontology. Fuck game design. (For right this minute. Sorry, game design, I still love you obviously.)

# 2018-01-04 16:01, in which we reflect on a more successful couple of prototypes and some specifics of The Method

Okay, so the first thing I want to say is that I finally produced a couple of quite prototype ideas in Unity that I think are actually worthwhile. Pleasantly, they're worthwhile for two different reasons.

__Shadows Only__. Just uses a specific Unity Light setting (the eponymous Shadows only on the renderer) to turn the entire game into its shadow. It ended up looking quite beautiful. I ended up setting it on a grey plane as well to get rid of any implications of a 'real world' - pure shadow. There are potential further aesthetic choices to be made here - notably what sound should be like in a shadow world, and whether it makes sense to have the same basic gameplay announcements (or rather the shadows of them?). There are also potential gameplay-oriented decisions that emerge from this. Such as emphasising the idea of _hiding_ in shadows (as a shadow) which becomes possible but would require a different way of seeing the world (and frankly the interaction between camera and shadows is interesting - a shadow world seen in first person might be quite powerful?). There's also a gameplay implication in _moving the light_ such that the shadows change over time. A day/night cycle could end up kind of intriguing - there are times you're invisible, times you're very precise (noon) and so on. So it's a generate idea. I think it makes the list of Light games I'll actually implement. Not bad for a small amount of work, and all stemming from a single technical setting.

__Walk Into the Light__. The prototype remodels the entire scene from scratch. It creates a tunnel of light for a single tank to drive through, emulating that idea of going into the light after death - it's one of the major cultural signifiedr of 'light', a case where 'light' is used as is to have major implications. One nice thing about this prototype other than the actual representation of the idea (which broadly works I think) is that it's still constructed out of the materials of TANKS!. You have the tank of course, the camera rig (sans controller), the tunnel is made out of the "cliffs" that surround the original level rotated and scales. And a spotlight is put at one end, the camera shooting down the tunnel. The clear flags is white so that at the end of the tunnel there's just white and not a skybox or a colour. Pretty effective for rapid prototyping. Like shadows only, the base concept has various implications. There's a process/aesthetic implication around how you construct scenes that aren't from the original game - e.g. are you "required" to use the pieces that TANKS! provides? I quite like that conceptually... still using those materials. And then also larger gameplay implications - as opposed to a single isolated scene you could imagine integrating this 'walk into the light' mechanic into the original game such that when a tank is destroyed it gets this experience, and the remaining tank is left along (for all time or until suicide). As such I think this is another game I'll be putting in.

__Process writing__. A point about this that is really, really frustrating. When I switch to an experimental branch I lose all access to process writing on my computer that might have been relevant to it. I noticed this when I wanted to re-read the previous entry here so I could remember design ideas I'd had relative to Light, and then realised I couldn't see them because they were in `master`. That's kind of stupid and inflexible. I could look at other branches on github.com obviously, but there's something so frustrating about not being able to work with the process independently of branch. I guess I can look and see whether that's a thing that could exist, but it seems unlikely? And what's the alternative? Two separate repositories, one of documentation and one of "real work"? (Is there an actual advantage to version control on these specific files? I guess I like the fact of their interweaving with the actual work so that you can see which state things were in while I was writing this stuff.) I just did some mild reading on this... sounds like there are sort of ways of doing this, but they're not fluid enough that I'd want them to be a part of the process.

__Process on the wiki?__. It looks like one option would be to have the documentation as a "submodule" within the larger module of the project. BUT that still leaves the two systems not tied completely together. Such that, for instance, if you check out the commit of the process entry you'd be able to see the build that it was about. BUT that's not actually 100% true any more with all these fucking branches and me entering process only in the master. Shoot. Is part of the solution here to separate documentation, rely on my own timestamping (or the wiki's timestamping) to reflect where I was in the process (such that the interested reader - should they ever exist - would note the timing and then look for the commits at that time to get a sense of the state of the project). So that would be to decouple process documentation entirely from development. I think I might be okay with that? (Next question would be whether the wiki is the right/a good venue for that? It is a bunch of flat files in the end I believe? I'll clone one now and look at it... it's completely flat. Note that this does _not_ provide a way to add and track screenshots etc. and other elements, only written texts...)

__Ugh__. Okay this process shit is turning out haaaaard. Hard. Hooboy it's turning out hard. I could clone the wiki to tankses/ the folder and then .gitignore it... that would keep things together locally for me. Then I'd edit the wiki and commit/push that to update the wiki online. That would be a perfectly reasonable way to track the process writing thing and it would keep things fairly clean.

__Images?__ The screenshots etc. elude me. They need to go into the repo if they're going to form a part of the overall project, but they can't be in the wiki as far as I can tell? ..... oh looks like if you're editing locally you can just have an images folder in there and even reference those images with a standard relative link... so that might be the solution to that aspect? (I'm still so poor at images and that's not an objective of this particular approach so I won't worry tooooooo hard. But I think I'm going to go with this wiki version. Which means I'm just about to create some havoc in my repo... wish me luck.

# 2018-01-05 10:11, in which the transition to the wiki worked okay but I continue to think about the implications for The Method longer term and just the current state of things

__Documentation as wiki__

Okay so I now have a folder called `tankses.wiki` in my `tankses` repository which contains the wiki repository. The main repository ignores it and when switching branches it leaves it alone, so it's stable no matter what branch I'm in. That is the solution to the core problem of the weird truncated branch versions of process documentation and allows a more fluid approach to documentation that doesn't rely on me switching back to master every time (and therefore kind of thinking about process as a 'master' concern?).

The downside as above is that now the process is detached from the main sequence of commits in the main repository. I don't know for sure whether that's a problem for interpreting the project, but I think it's worth just following through to see how it feels. The big issue, if it is one, is that the process is no longer associated with a particular state of the codebase. So you can't switch to a specific process commit _and_ then be able to see the state of the actual project itself at the time of writing. To do that you'd have to be reading the process, become curious about the state of the project, and then go find the commit that corresponds to that moment in time (presumably the commit directly before it).

To the extent we're talking about writing an app over the top of all this it would be possible to merge the two repositories' outputs after the fact with the API. Though it's also true that this vaguely begins to feel like its leaning too heavily on the GitHub wiki approach? BUT on the other hand because the wiki repo is just a flat folder of named files, they're pretty independent as well (unless you start throwing around internal wiki style links to other files which I don't yet forsee doing? And again you could account for this in a higher level system for interpreting these projects. Obviously you'd like something super agnostic... but at a certain point you _can't_ do that because you can't just interpret completely arbitrary process files? At the very least the wiki files are plain text, which I think is key.

That tool is not going to be easy to make. But I don't think separating process journaling from the main repo is necessarily a bad thing. That's my final answer.

__The project "in general"__

After yesterday's work on Shadows Only and Walk Into the Light I feel better about things. At a minimum I think it's starting to be interesting enough that I can see how we'll have interesting conversations in CART 415 and I can see that there's an ability with Unity to rapidly create little scenarios and configurations that point to larger ideas (e.g. for the rough prototype(s) week) and then to polish them into something closer to what you want (the second week) and then to make them releasable (the final project weeks).

I'm less certain about asking teams to make multiple prototypes? But it seems like the best way to make it fair? But perhaps not. Perhaps not. Plus if I let them pursue one it might be super slick and cool, and I don't want them to lose that opportunity. Here I am, musing about course design in public. Mistake? Nah.

__Okay__

I'm going to go write some design shit in the design shit area.


# 2018-01-05 16:38, in which, at the end of a long day, I reflect a bit on the work done in relation to overall process and The Method

Today was a productive day both in terms of doing some actual design thinking (I wrote a pretty enormous entry in the LIGHT journal about design considerations and used it to generate some potential experimental forms and design concepts) and in terms of actual experimentation in the engine itself (I create four new scenes for thinking about Light, including a relatively sophisticated Vampire Tank implementation I felt proud of myself for building).

Process-wise today was interesting in both those vectors...

__Designing__. After a slow start I'm getting better at thinking about actual design for the project. A lot of that has been setting myself free from technocentric thinking about just _this_ engine and just _this_ technology and just _this_ template game. Allowing myself to alter that game or not care about the game itself at all, but rather viewing all its pieces as things that can be reconfigured into new experience has been really refreshing. It means that plenty of the things I'm producing don't resemble TANKS! in a straightforward way (tanks shooting each other) but they're made of the same general stuff, and I think that's genuinely interesting. Along with that, doing a semi-formal enumeration of light-in-Unity and light-in-TANKS! and the structure-of-TANKS! was very generative for potential interventions and designs. It allowed me to think in metaphor in pop-cultural reference in technical approaches and so on. It helped.

__Prototyping__. This is perhaps literally one of the first times a project has revolved so much around semi-free form prototyping as a way of thinking. My normal process has been very much to conceptualise the project pretty thoroughly and then to code it, with design changes naturally occurring as idea meets technology. Here the process definitively involves more "open ended" conversations with the technology where I'm trying to implement a piece of an idea or even just to apply a specific technical effect to the base game to see whether it sparks any thoughts. It feels conversational in a scarier way - I'm not always in control, it doesn't always tell me things I want to hear, it bores me or disappoints me frequently. Feels like I'm learning a lot from this process.

Overall the project feels like it's finding its feet, which is a huge relief after several days of feeling quite defeated by it. I've freed my mind a lot more in terms of design possibilities while still maintaining what I think is a good level of "conversation with materials" thinking - where the materials are a combination of TANKS!'s literal materials (models, lighting, etc.), TANKS!'s rules (as represented by scripts) and then also Unity's technical materials in the context of Light specifically.

But boy oh boy. This has been _intense_ right? Quite a ride. Tomorrow I need to write a new MANIFESTO as I think things may have changed a bit since the first one.



## 2018-01-13 14:28, in which I reflect on the current state of the project after having performed many more experiments and integrated an AI

A lot has happened in the project since 5th when I wrote the last entry. Notably I taught the first session of CART415, I implemented an AI, and I added multiple experiments (No Light, Vampire Tank, Split Screen, Surveillance, Strobe, Do Not Go Gentle).

I'll try to split this into a few sections as I gather my thoughts.

__Implementing an AI__

I followed Unity's [Pluggable AI Tutorial](https://unity3d.com/learn/tutorials/topics/navigation/intro-and-session-goals?playlist=17105) which leverages the existing Tanks base code in order to add simple AI agents to the project. So there's now a patrol-and-chase tank and a weirder (shittier?) patrol-and-scan tank. They're nothing to write home about per se but: a) I did learn quite a lot about ScriptableObjects and a component-based AI from following the tutorial, and b) the AI is, I think, _good enough_ to serve as an agent in the world of the game for any variations/ideas that involve needing non-player-controlled tanks - it frees the player to take up other roles in the world, potentially.

The feeling of being in the world of the game (as a tank for now) with other tanks doing their own thing is good. Totally turns it into a dynamic-feeling thing to experience and re-activates the ways in which it is a "good game" when you're running the scene on your own, rather than playing the two tanks yourself and thus feeling bored.

__Teaching CART 415__

The first session of the course went well and I think the students are going to enjoy the ideas being the project and do good work. The nature of this project leads me to think that I'll probably be best off spending my personal lecture-time discussing what I'm doing with TANKS!ES and how, rather than focusing too much on either theory or more abstract presentations of the Unity engine. This gives context to both those things. A bit of theory and external interest is key of course, but the main part of the educational nature of this has to be able grappling with the real technology and its relationship to design. Conversation with materials. Which I should talk about this coming week.

We've got three weeks to work on lights and camera for the course, so I'm looking forward to that process.

__New work__

I've made a few more experiments that were pleasing. Vampire Tank was especially powerful for me because it involved a coding "challenge" that extended my engagement with Unity a bit further than usual (raycasting from multiple points on a tank to determine if it's in the light or not). It works pretty damn well and feels like it'll open up a couple of possibilities.

Generally speaking a very nice outcome of the project continues to be that I find I'm able to work with the materials of Unity fairly fluidly, while remaining kind of in a learner's state. So a good balance still between being surprised by the material and being able to still shape it in directions I think are valuable.

__Git__

So far so good with git. I experienced a rebase today when I rebased the AI tutorial into the master. In retrospect it may have been better to just merge so that I could cherry-pick the commit, but I became worried the merge would be ugly. Maybe it would have been? Just don't know. The consequence is I'm not 100% sure how beautifully I can integrate the AI into the currently-existing experimental branches.

__Actual releasable versions of games?__

Something I haven't done at all is begin working on an actual release candidate of any variation - it's been pure experimentation. So I'll have to encounter that at some point. I definitely have experiments that point to what I think will be worthwhile release games, so I guess I just push on that some time. I have some concern that _polish_ will trip me up some how. As always, need to try to balance polish versus just-getting-it-done. With the greater weight placed on the latter.

__In the end...__

It continues to go quite well. Definitely don't have a shortage of ideas for experiments, and I feel like a healthy number of the experiments point toward worthwhile releasable games. It still feels like this is a project that could eat the entire year (if we're talking about all the series of TANKS!ES games), but there's a real pleasure to be had in this form of experimentation and development of ideas so closely between me and the affordances of the engine.

I should probably write another blog post where I just reframe the overall project again? I'm thinking also just in terms of posting something to the TAG website.


## 2018-01-17 16:33, in which we think about the emotional cost of the method, git+unity problems, and how to keep moving during the semester

__Git + Unity__

One thing that had me down recently was noticing during presenting stuff to class on Monday that a) the AI tanks were sliding the hell around and b) the particle effects were busted. Fortunately I now understand (kind of) both these things:

a) I turned off "kinematic" on the AI tanks's rigidbodies because they weren't responding to the physics of shells. BUT it turns out that NavMeshAgents kind of need to be kinematic because otherwise you end up with a conflict between the agent and the physics. It's probably fixable with some coding that involves switching things on and off, but for now I'm going with keeping the agent part working properly.

b) The particles weren't broken by me. It turns out if that sometimes when I switch branches (like from master to experiments-light) it breaks something in the assets and causes the particles not to display correctly (guessing the material gets broken somehow, but it's not visible in the editor). If you reimport all the assets on branch switch manually (rather than the automatic refresh that Unity does when it detects the change) then the particles work fine again.

Now that's some pretty boring-ass writing, but it's been a preoccupation for the last couple of days, a genuine source of woe - particularly in relation to continuing experimenting because it felt like if I didn't have the base game working properly I couldn't call the experiment legitimate.

__Non-physics AI?__

On that front, I _am_ a little concerned that the AI units not being affected by physics is in a way incompatible with the project. To the extent that the base tutorial is being taken as the key _material_ I'm manipulating/changing, it seems like the tanks should all behave consistently with the core tutorial's understanding of them. But that's not "possible" with navmeshagent, so I either have to suck it up or figure out the workaround.

(Also I'm feeling irritated by the game manager in the context of AI - it demands single player with multiple AIs at the moment so that needs fixing.)

(Also my fucking h key is repeating sometimes now. Pretty uncommon, but it's real.)

__Emotional costs__

Every project has its highs and lows but this one has felt particularly charged somehow. I think it's a combination of the scale (it's big, it feels like it could occupy me for a year sometimes), the technical challenge (I'm not bad with Unity and I'm more than capable of learning what needs learning, but it's a major workload that I don't have when working in Phaser for instance), and the conceptual challenge (I'm perpetually a little uneasy that I haven't settled on a strong conceptual position for the project, though perhaps the project itself is about finding that conceptual position?). Anyway, all that means that I'm spending more time than I'd like feeling concerned. And The Method is part of that - the drive to do a Really Good Job™ of this like a show-pony.

__Time__

I'm teaching two courses this semester and at least during the high-intensity opening to the semester I haven't found as much time as I'd like to carry out further Unity experiments and thus keep up a reasonable pace of work. I think it's fine if I reach the end of the semester only having generated experimental work and not releasing anything, but at a certain point my self-worth is going to start diving if I don't release something.

Maybe the Game Jam will help?

__When will it be ready?__

I keep returning to the general question of when, for instance, TANKS!ES: Light would actually be considered done. When can I release something like that? This loops back to the conceptual position. How much exploration of light is enough?

I don't know.


## 2018-01-21 17:05, in which I keep struggling to maintain my connection to this project in the face of other commitments

One thing I can say about this documentation process is that it's incredibly helpful in terms of being able to commit a small amount of time to reengage conceptually/intellectually with the project without having to deep-dive into implementation details and the terrors of code and the Unity editor. The last many days have been such that it's been borderline impossible to carve out enough time to really sit with the editor and implement more of my experiments. In the absence of that, it's important to still make an effort to think about and grapple with the different levels of the project, though, and so that's where writing can come to the rescue a bit.

__On the other hand__ you might also accuse me of using this practice of writing constantly as a kind of avoidance strategy? Like, maybe if I wrote a little less I might make a little more? It's possible, gentle reader, I don't know the answer to that one.

__The base game__ feels fairly solid now, for the record. I've fixed the trouble with particles and with the AI tanks not being affects by physics. The former was just a weird asset importing issue combined with Source Tree I think, the latter seems to have been repaired by closer attention to the physics parameters on the AI rigidbodies and disabling the kinematic flag. This does mean that I've returned to a sense that I have a solid version of the game underneath the experimentation, and that includes the AI, so that's kind of a big relief to be honest - there was an existential gulf opening beneath me as I contemplated the feeling of not even having the _tutorial_ under control.

There's nothing much more to say or do except to __keep having ideas__ in the various categories (but perhaps especially Light, Camera and Sound, since they're the most pertinent to my teaching as well), to __keep implementing__ small technical tests of those ideas, and eventually to find my way toward the idea of a "releasable" version of an idea so I can grapple a bit more deeply with what needs doing when I transition to that level. For example I'm a bit unsure about all the UI stuff - do I want the "Player 1 wins" stuff in there at all? Points tracking? Or is it better to strip that back in favour of never ending war that resets as soon as it's done? That's easily accomplished with some minor script changes...

Though making a comprehensive decision like that about _all_ the variations might be against the spirit of the project - that UI and those design decisions around victory and rounds and so on are part of the nature of the underlying game that should be addressed in variation individually?

Anyway, the thing to do more than anything is to keep having ideas and to keep fooling around in the editor I think. And so I will. Might need to go and tidy the existing experimental branches so they actually work properly again in terms of the improved approach to AI. I'll do that now.


## 2018-01-22 11:43, in which I think briefly about conflicts between commit message/description information and journal information

Just wanted to make a note here that I felt a definite confusion about where I'm writing my thoughts about different experiments as I make them. By default I started writing my considerations of a specific experimental effect in the commit description, but as I did so I started thinking about a future version of me who might want to read those thoughts and then how inaccessible they actually are in the GitHub UI. In fact those sorts of more philosophical/design meditations are better placed in the specific design journals? Collated and thus able to more straightforwardly be related to one another?

But if so then what goes into the commit? A more pithy thought about the specifics of implementation?

I suspect a major element here is simply that because my objective is _technical experimentation_ in the first place, it's overkill to write design notes in the commits because I need those notes to be more formally registered as part of the design documentation itself. Whereas in something like Sibilant I used those commit notes to think quite specifically about technical impacts on specific design decisions, and then wrote further about them later on?

At any rate, this disjunction between commit messages and process journals is quite a tricky issue. Really need to think forward, to a certain extent, to how they commit messages might be _used_ in the future - they're more functional for that? Whereas the journals are really important _during_ the process for collating design thinking and decision making for practical use by my as designer?

I should also, while I'm thinking about this, write a new Conversation With Materials entry here to report on "progress"...


## 2018-01-24 14:31, in which I want to talk about what I'm talking about

I did some good notebook work in Odessa this morning. I'll probably try to photograph and integrate them int... I should just do that now. Okay, much later here we go:

![](images/2018-01-24-tanks-1.JPG)  
![](images/2018-01-24-tanks-2.JPG)  
![](images/2018-01-24-tanks-3.JPG)  
![](images/2018-01-24-tanks-4.JPG)  
![](images/2018-01-24-tanks-5.JPG)  
![](images/2018-01-24-tanks-6.JPG)  
![](images/2018-01-24-tanks-7.JPG)  
![](images/2018-01-24-tanks-8.JPG)  
![](images/2018-01-24-tanks-9.JPG)  
![](images/2018-01-24-tanks-10.JPG)  

Those notebook images actually fit pretty well with what I was going to write about here anyway, which is actually the important "realisation" I noted down in one of the images:

> __To have a conversation with materials, you need something to talk about.__

I've been enjoying that idea of Schön's conversation with materials and trying to tell myself that's what I've been doing with the materials of Unity, specifically the ontological categories of existence represented by GameObjects, but a huge part of the struggle I've been having is that we didn't actually have a topic of conversation. As such, all my design approaches were kind of like abortive one-liners at a bar or something, or "you make me think of X" kinds of things. There wasn't a lot of substance or consistency to what I was addressing with any given experiment/design.

In a lot of ways it's like the manifesto problem in a specific case. A manifesto can't be entirely about the idea that you're going to address the technology in a specific way, you also need something you're investigating _with_ that technology. A game can't be purely about technology, and the idea of the subject of conversation just being "Tanks!" is too vague and broad, akin to saying "tell me about yourself" as a conversation starter. Awkward.

All of which is to say that I already wrote in Manifesto 00: "_Unity, we need to talk about all this violence._". Tanks! is a perfect foil/vehicle for a conversation about a specific kind of violence in videogames - that kind of negligent, casual, cartoonish, functional, "abstract" violence that we're meant to just accept. It's a beautiful example of it, well designed, simple, attractive. It's implemented with a specific tool, Unity, which I'm claiming has specific "ontologically categorised materials" (GameObjects), which can be queried and worked with in the context of violence.

And really it's quite probable that what I really want to have a conversation about is how _problematic_ the violence is. I want to be making work that interrogates or otherwise brings to the surface violence. Obviously while avoiding making stupid shit.

But anyway the point here is that that gives me some much more active parameters to work with. So that for example _A Lack of Clarity_ (which is what I'm calling _Don't Clear_ now) uses the fact that the "Clear Flags > Don't Clear" option leads to a beautiful but entirely illegible experience of the game. Even if you can enact the violence it's representation is destroyed and strange. (And the fact that I now have this structure aids in questions like whether I should even have the UI displaying the rounds, whether I should even enable the death of the tanks in the first place in that context? I can see answers to those even now.) Something like _Vampire Tank_ clearly makes a lot less sense - Nosferatu Tank is a fun and interesting idea, but it's not at all clear what that has to do with a conversation about violence unless I can make an argument. _Dancing in the Moonlight_ does make sense in that it recasts the game as being about motion, through a (tenuous?) connection of the spotlight as an indicator of performance on a stage. And so on, I can write the actual design insights elsewhere.

As I write all that I think that I think it's a pretty big deal. It gives me a solid way to determine what makes sense to go in. It relieves me of tech-for-tech's-sake ideas with no grounding. It allows for simplistic games like _A Lack of Clarity_ because they're positioned the right way.

Makes me wonder about titles though. If I call it "TANKS!ES: Light" then there's no real indication there that this is about querying violence. Will need to think about that in terms of the overall messaging?

Okay so that's really what I wanted to get off my chest. I think I'm ready to return to the battleground of actually doing design (including some of the ideas in the notebook).

Last query/concern: will I miss out on "good" games about violence because they don't fit the ontology-based conversation? Is the violence idea overly dominant and so the idea of the series being based on the ontology is weakened? These are difficult questions that I do not know the answer to right now. Hope my entire argument doesn't fall apart eh!

Better stop writing before it does.


## 2018-01-26 08:59, in which the project trembles on the edge of incoherence yet again

I stopped writing last time and felt pretty okay with things, but since then: less so. The project still feels quite baggy. I did a useful exercise over in the Light document which concerned kind of addressing the abstract level of how you 'converse' about violence with the Unity engine, that meant ideas like

- prevent it
- obfuscate it
- remove its valuation and reward
- turn it into something else
- make it more troubling
- omit it
- repurpose it

"And so on." However, the problem now I think is that the whole thing feels _prudish_? Like the focus very easily slides into a blunt idea like "violence is bad" (which, well, it pretty much is) and the topic becomes more dominant than the conversation itself? An issue with high pressure/profile subject matter like this perhaps? The knee-jerkability of such things?

The fundamental _point_ of this project is the conversation with materials. That is, working with (talking to) Unity's fundamental building blocks as a way of understanding them and their relationship to game design. Or perhaps as a way of making them apparent to the player? For the player's consideration. (Does that all just collapse into gimmicky fourth-wall breaking?)

I mean, something kind of hilarious so far is just how generative the project has been _textually_. I mean, jesus. Not so much game, but a lot of essay. Just crossed 17,000 words for this specific process journal, for example. Project in full would be way over 20,000. To what end? Well it's good to struggle with ideas. And I will allow myself to say that I think the projects I've struggled with conceptually the most have often been important in the end. It reminds me of Jostle Parent in some ways. I really, really struggled with how to do that game and be true to its core - and I think I got there, but it wasn't at all easy during design and development.

As is maybe often the case, the entry point for this project was simple: make games that formally explore the core affordances/ontology of Unity; use the Tanks! tutorial as a "way in" rather than attempting to design brand new games. That got me to the "conversation with materials" which is a powerful metaphor for that kind of process. But then it turned out the conversation felt sterile when it was, in a way, just "talking about the talking itself" to some extent - there was no _reason_ to make specific design moves. Thus the introduction of the "let's talk about violence", which really ends up sliding into "let's talk about how violence is a bad thing", which is a more boring thing to talk about?

So do I need to retreat a step? So that we're at

- I want to think about Unity as a _material_ for videogame making
- I identify the GameObject menu hierarchy as (one of?) Unity's _ontology(ies)_ and thus as an affordance for proceeding _formally_ (entity by entity)
- I select a pre-existing game, Tanks!, as a further material(?) to base the investigation on, making the approach about _variation_ rather than working from scratch [This seems unclear]
- Tanks! is a powerful object in that it represents one kind of _Ur-game_ - two entities in motion attempting to destroy each other with projects - and displays many of the characteristics of "good game design" (accessibility, usability, functionality is its various uses of Unity's material) [Important to note that Tanks! already uses the ontology of Unity in its own way, that has to be acknowledged in this work, and I think I do.] [Note how many words this is. Sign of a lack of clarity I imagine.]

It's at this point in the sequence that my move has been to say

- Tanks! is representative of the _casual violence of games_, and therefore can be seen as a platform for questioning/exploring/problematising/critiquing/resisting that casual violence

That's a way of characterising Tanks!, right? It's one way of saying what it is. Another is to say that it's representative of highly conventional design traditions, conventional design moves, oriented strongly toward usability, accessibility, functionality, fun, and so forth.

__Subject versus Object?__

So I guess one way of saying what the problem is, is that the _ontological examination of Unity_ (object?) is a big idea, and a _critique of casual violence through variations on Tanks!_ (subject?) is also a big idea. I'm currently trying to do both at the same time in some sense, and it could be that the ideas are too big to be collided like this? That it leads to obscurity and confusion both for me personally and for the designs and consequently for a player?

If I were just doing the critique, for instance, I would make variations akin to the drawings from the previous posting in this sequence where it's riffing on ideas for how to intervene in the violence of the game. That would be an appropriate game to call "TANKS!ES" perhaps?

The problem is that the original project is based on the former, the ontological examination. The reason I thought I'd bring in violence is to give something to push against when thinking about the possibilities involved with the ontological entities. I was finding that just working with Light in the abstract led to too much drift in terms of design possibilities, from metaphorical light to banal things like not even having light. Part of this is just how intensely _boring_ Tanks! is as a game... it feels like there's not much to grab onto in terms of generic variation because it sucks?

Perhaps I need to think about a kind of pacifist approach?

Perhaps I need to just make a few things and see what happens?

Oh boy. Let me do that for a while and come back.
