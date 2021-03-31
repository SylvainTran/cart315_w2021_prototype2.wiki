## Design question to test

This game is a talent and produce management simulator with an accessible theme. It was mobile-oriented. It's about RAISING CUBS, and one's influence over different generations. It's about families leaving lineages and statistics/choices stacking up in an entertaining way.

***

Keeping the game's definition in mind, the design question is, what are players' desires with the economy of the game? Is this worth turning into a factory simulation kind of game, or do people lack interest/connection in the management of the characters? 
The hypothesis is that people will pay more attention to the game mechanic of grabbing and lifting cubs, and will wonder how to deal with the statistics of the characters. They will also wonder what the objectives are and where the challenges and obstacles are.

## Challenges and obstacles

They aren't in the prototype.

## Major build iterations

Design Interests: Training sim game with a deceptively light theme, e.g., NOT for kids, but seems like.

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

As I put more and more effort into the cub placement interactivity in the training centre, I realized that a lot of rewarding moments can emerge when cubs are grabbed with FX and sound, simply. A simple rotation around the Y axis too makes grabbing cubs look rewarding. The point is, all these actions could have gone through the menu UIs, but I despise the UI in Unity, so I tried to make it more interactive without it. I also failed at putting up Bolt UI stuff into the game -- integrating Bolt would require at least another week of experimentation, time that I do not have. Anyways, now it seems the game could become an animal processing factory kind of game, where the player drags animals and interactively micro-manages parts of the processing production of animal produce. Meats, milk, cheese, etc. It seems this direction is more engaging for the player and more realistic against the deadline tomorrow, too, but I think I found the "rewarding" aspect of the game after putting more effort on the grab cub mechanic with the mouse. It's bottom-up.

## Design hypothesis/question, and a priori conclusions

This game is a talent and produce management simulator with an accessible theme. It was mobile-oriented. It's about RAISING CUBS, and one's influence over different generations. It's about families leaving lineages and statistics/choices stacking up in an entertaining way.

***

Keeping the game's definition in mind, the design questions are, 

1- What are players' desires with the economy of the game? 

2- Is this worth turning into a factory simulation kind of game, or do people lack interest/connection in the management of the characters? 

The hypothesis is that people will pay more attention to the game mechanic of grabbing and lifting cubs, and will wonder how to deal with the statistics of the characters. They will also wonder what the objectives are and where the challenges and obstacles are.

3- Does the idea of changing the buildings to change the cubs inside of them worth pursuing?

4- The players will be most interested in growing the cubs' stats, even at a basic level.

5- Interacting through a POV clicker game is relaxing enough to focus on mini-games and management. This is to test.

6- A UI-based game hybrid is OK for this kind of management game. This is to test.

30-02-2021

I mainly started adding step by step instructions with a friendly-looking NPC.