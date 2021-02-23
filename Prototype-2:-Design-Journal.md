## Design question to test

This game is ABOUT RAISING CUBS, and one's influence over different generations. It's about families leaving lineages and statistics/choices stacking up in an entertaining way. Edit: It's about managing property and produce values in an economy.
***

The design hypothesis : Do PEOPLE CARE ABOUT THE CUBS THEY RAISE AND TRAIN, AND IF SO, DO THE BUILDING ARCHITECT MECHANIC ALLOW THEM TO EXPERIENCE THIS RELATIONSHIP SUCCESSFULLY? ARE LAYOUTS INTUITIVE ENOUGH?
Edit: 
The design hypothesis will be about asking what are players' desires with the economy of the game. Is this worth turning into a factory simulation kind of game?

The prototype must test that question. For it then, the scope is as follows: 
- Make the cubs prominent in the game. They are randomly generated (their stats and names).
- The player must be able to alter their statistics over time. 
- The previous must be made engaging especially because it's done through forms and UIs right now.
- Idea from the traps prototype: Give instant feedback that is close in time with the player input in a rewarding and explosive way, and maybe show the cubs react (play a simple animation).
- There must be a simple clock/calendar system to see the cubs progress and age.
- The previous process must not be straightforward: there must be obstacles.
- The main obstacle are other cubs!? Cubs naturally tangle and fight each other in the nests/buildings: Player must solve/manage these tangles. ALSO, there might be evil forces around
- The tangles are as follow: Cubs must be trained at a location. They must stay at that location for a dynamic/fixed period of time long enough to complete experience milestones and increase their level. HOWEVER, while they are staying there, THEY get tangled with other cubs training at the same place (all cubs train in the same buildings). A TANGLE FACTOR grows overtime, given by some indication.
- Two cubs are TANGLED with each other if their stats are either the same, or TOO different in one or more specific area (statistic) by a significant margin. E.g., a cub with high STR is very different than a cub with high INT. If this match happens, they will be TANGLED.
- Cubs in a TANGLED state must ... (CANCELLED IDEA)

## CUBS AS LABOUR FORCES

- I think watching the cubs mutate their stats and become units of a productive society would be INTERESTING. The game's rules is simply to maximize/balance a generation of cubs living in the town's outcomes. No right or wrongs other than seeing what happens from the cubs' actions.
- There should be some obstacle to this: the obstacle may be that if YOU train too many cubs in a certain way, then a certain thing will be sure to happen afterwards. WHAT will you do?

## STREET GAME DESIGN
- IDEA FROM STREET GAME DESIGNING: WHAT IF WE TREATED BUILDINGS AS NARRATIVE SPACES? BUILDINGS ARE THE METAPHOR
- THEN THE MAIN GAMEPLAY MECHANIC IS TO ALTER THE CUBS' TRAINING/NARRATIVE BY CHANGING THE TRAINING BUILDINGS' SPECS.
- THE RELATIONSHIP IS THUS: CHANGE THE BUILDING, CHANGE THE CUBS!
- BUILDING TYPES/SPECS: SPACE FACTORS can include, number of training slots per TRAINING PROGRAM.

I got this stupid idea by doodling something on photoshop. I had to draw the building itself so it made me think about the space. The cubs are contained inside: so WHY NOT change the container? Then I recalled street game design prototyping in 351. PEOPLE are going to a party. They must call each other, but they can only call once, and they must communicate to each other via the layout of the building. LET'S do abstraction on the building's architecture in-game. THE PLAYER is a what is called a TRAINING ARCHITECT. This assumes a STRUCTURALISM view point, philosophically and psychologically. But the play is in the extreme. So I manipulate the layout of the building, I get a different result. How exactly? This is too high level. The narrative space/building metaphor must MAKE sense to the player, can't be too absurd?

Low level:

This is the angle. There are two versions to PROTOTYPE FOR and test. Put everything in this: Is the engagement in the game IN the way the buildings' layouts are changed, OR is it MORE in seeing the consequences of doing SO? E.g., does the way it is implemented matter or is the training metaphor sufficient for the experience? (I'm still reacting against the experience of filling questionnaires. But questionnaires can be made interesting?). This is the time to merge science Research Design methods and game prototyping! Likert scales as questions? DATA!

Independent variable (IV): the mechanism of altering buildings 
Dependent variable(s) (DV): the excitement in seeing the cubs's stats CHANGE / progress / level up
Null hypothesis: Changing the mechanism of altering buildings does not influence the DV.
X1 > Y2 hypothesis: Changing the buildings' layout values/specs is significantly more engaging 

- 1a: Players change the buildings' layout values / specs (training metaphor) by altering forms with sliders and checkpoints
- 1b: Players change the buildings' layout values / specs by 


Stretch:
- Cubs must be able to get injured or die, or become some destructive force that the player must have to put down (this is an engaging consequence).
- There must be a feedback loop of punishment and rewards: the evil forces must be able to kill the cubs or alter them in some way.
- The player must be able to send the CUBS to fight evil forces in some way, to see the rewards of their training effort
- The player must be able to see the CUBS do something interesting in society after a certain period of time
- The player must be able to compete with other towns with AI, to see the point of the game
- There must be a winning condition: a fixed length campaign, for example, a race to have the highest amount of resources / cubs with impact
- " " a lose condition: all cubs dead

EDIT: This is out of scope. The cubs shouldn't have to be directly interacted with beyond the ACADEMY. That's way too much.
Instead, simulate what happens afterwards? Or make it light enough?
I hypothesize that people will be like, meh, okay. They will try to maximize stats for the cubs as that is the most interesting thing to do. But if the choices are arbitrary, it won't be interesting. So, we need a simple feedback mechanism to prevent them from simply raising cubs.
This is a well-solved problem in strategy games.

## Major build iterations

Design Interests: I/O. New Unity Input. Testing with a gamepad. Not sure yet. 
A short Fable? A game with a clearer goal than 1a/1b. Training sim game with a deceptively light theme, e.g., NOT for kids, but seems like. Thought it would be funny.

## Design Diary
_10-02-2021_

Started loosely thinking about it. Too tired to do much.

_11_02_2021_

Still unsure. Got busy with other courses. Hmm... Thinking about a builder game, or a better combat game. Or a vending machine puzzle.

_12_02_2021_

Thinking about puzzles. Boolean algebra logic puzzles are convenient, but are they really interesting? I remember playing runescape and there was such a puzzle in the Draynor Manor's basement. Players walk around and activate levers (each lever can be switched to a binary on/off state.
If my computer architecture/organization class means anything, I could take any arbitrary function F(x,y,z), like F(x,y,z) = x'+yz and the solution for this function would be the puzzle's solution. Using NAND/and/or/xor gates. So lever A would be mapped to x, and one correct solution would be to leave it switched off (x'). Lever B (y) and lever C (z) would both have to be switched on (yz) to represent a solution. But then either A OFF or BC ON would work. So that could represent a flexible option (maybe mapped to a flexible narrative choice system?) for we have two solutions, or that would cause confusion. So maybe we could focus on AND conditions which would make sense, but it would be needed to check if any other equal combination exist and could throw off the puzzle. A simpler approach is to simply decide which levers represent solutions, but I think this digital logic design approach is probably used in real games to some extent due to its usefulness.

However, from my own experience playing those puzzles, it wasn't so interesting to walk around and activate levers by trial and error, which is the default (and often less costly) iterative problem-solving approach.

On the other hand, yesterday night I started writing a terminal console prototype. It was loosely based on old console games. The player gets paid a salary for training their skills/spells as a wizard in a little town. They um... just train their skills indefinitely. 
But what if one could tell a parable/fable? I have the image of an old wizard and a spoiled brat princess. It's probably some loose association from the book "The Name of the Wind" by Patrick Rothfuss that I've read a long time ago. 

If I took the idea of mapping boolean logic levers with narrative choices, this would cause a problem. First, narrative puzzles aren't probably as clear cut in terms of right and wrong. They're hard to write too. It wouldn't be clear to the player that there was a solution to a dilemma unless it was explicit or they could experiment with choices. I feel this is out of scope, so I'll back track.

I'll have to try something tonight or over the weekend, as this is rapid iteration prototyping not only top-down planning! Bottom up and top down approaches, I need.

The idea of using projective stimuli from Alice in WonderLand Error was interesting. What if I could take something from there and expand? 

_13_02_2021_

After rehashing multiple ideas, I decided to start the first iteration from my terminal console version that I was toying with. So the game will be a vocation training/coach sim. Basically a bunch of drifters end up in a vocational center and you're the person in charge of them there. The player is a wizard that is able to train their students in an entertaining way.

_14_02_2021_

But what are the stakes of such a stupid game? It's like hamsters in a cage. It'd be funny to watch your trainees sit and take your training regimen and then walk off to some mission or arena and massacre each other (in a light way). Yes. That could work. It's just like sending them off... to their fate... The output/rewards? Watching them either survive or die. Whatever they become, there's a result that the player will know. Maybe they make children too, and we get the next generation. I'll try something tonight. First of all, I should decide of the representation of the game that seems intuitive.

_15-02-2021_

Focus is on creating a management game core game loop with simple rules that make sense. Based on logic and stats for this one. FX and text logs? It's like a simulation.

I wrote some code for defining character sheets. Basically, I'm trying to test the hypothesis that a mini cub farm/raising enterprise could be stimulating to a player, using only UI interactions and some waypoint AI characters moving around as a displays. 
Trying to see if a game that puts you in the role of a Momma Cub raising orphaned cubs could be interesting.

_16-02-2021_

Planning for the game.

_17-02-2021_

Studied up some Unity features I would need. The UI is a pain. Was the playtest day though, didn't get much done.

_18_02-2021_

Had to sprint other courses.

_19_02_2021_

Yeah not much today either, some database scripts and refactoring. Ugh.

_20_02_2021_

Added placeholder art assets, bolt ui manager, and base scripts for cubs and buildings.

As I mull over the game, a few paths open up. The first one is to incorporate the idea of "sponsors" into the game rules. The winning condition is that your sponsors keep funding your training program/Cub Club. They will adjust their funding depending on the performance of the CUBS during the Ring of Fire test, when they reach it. The Ring of Fire is the examination test of the cubs: their statistics, player guided talents, and player chosen acquired "experience slots" will determine performance in the Ring of Fire. Depending on performance, more budget is allocated to the player, so more upgrades and more cubs to train, higher training action tiers to try, more research funding, etc.

The second interesting thing is to see cubs' generational family development. What if your cubs become the founders of some new place? But this is cool and interesting but probably out of scope. I'd go with the first one, the sponsors idea. It's like a management strategy drama game. About that: there could be "live events" in between cubs' training lives?

_23-02-2021_

As I put more and more effort into the cub placement interactivity in the training centre, I realized that a lot of rewarding moments can emerge when cubs are grabbed with FX and sound, simply. A simple rotation around the Y axis too makes grabbing cubs look rewarding. The point is, all these actions could have gone through the menu UIs, but I despise the UI in Unity, so I tried to make it more interactive without it. I also failed at putting up Bolt UI stuff into the game -- integrating Bolt would require at least another week of experimentation, time that I do not have. Anyways, now it seems the game could become an animal processing factory kind of game, where the player drags animals and interactively micro-manages parts of the processing production of animal produce. Meats, milk, cheese, etc. It seems this direction is funnier and more realistic against the deadline tomorrow, too, but I think I found the "rewarding" aspect of the game after putting more effort on the grab cub mechanic with the mouse. It's bottom-up.

The design hypothesis will be about asking what are players' desires with the economy of the game. Is this worth turning into a factory simulation kind of game?
