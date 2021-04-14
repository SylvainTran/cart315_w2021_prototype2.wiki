# Thought processes

_Thur Apr 8th, 2021_

### Problems

It struck me as an interesting idea to have the player enjoy the scenery a bit more. The player can tell the workers to rest after working hard, but the player him/herself does not rest very often. They are always in a state of tension and command.

### Solutions

One possibility is to make the current overview of management a "mode". Players could enter or leave this mode at will.
The other mode would be the "adventure mode". They could just walk around in third person view around their business stead and possibly the town.

_Fri Apr 9th, 2021_

After finishing up the game loop over the weekend, I want to consolidate all that I have so far, and make sure it's relatively bug free.
I also ruminated about creating variations of this game later. The theme for Momma Cub is the rural side. Another variation could be an Adventurer's Guild, or some kind of military planet world.

I've been wondering about how to make the game feel like a seamless world. One playtester mentioned that the CLI felt like a serious disconnect with the world. I agree and disagree at the same time -- it depends on what games you played previously. Yes, it seems odd to have the player bash commands in an input field that floats in the screen over the game, but I don't see it as a problem by itself. Having played a lot of games with terminals and even those where you trigger the console ` to mod something, I just feel like it's "something you do inside the game" experience. I wanted to play with that angle a bit. Because it's not a game world where "immersion feelings" are capital as it would in another kind of game, like a horror. Also, a lot of eastern games that were highly creative presented "disconnect" things and for some reason, I always liked that. The internet itself is pretty much like that, too?

Now I'm thinking about the _experience_ and _core feelings_ that I want the player to feel. I've spent most of the time working on functionality out of necessity, but I know I lost track of the user experience a lot. Looking back, I've played the game a few times and the need for a less tense, relaxing mode seems to emerge. I'll just finish up the game loop and get to that idea soon.

Another thing to do is to make the workers' names and tasks clear to the player. If they don't see those, they couldn't possibly use the commands successfully. On that note, I'll have to make the commands well visible in-game.

_Addressing the issue of The CLI weirdness_

After placing a third person view controller for the "rest/relax mode", I realized that an idea to make the CLI sensible or more connected was that I could place a computer or machine in-game and have the character walk to it. That would bring up the CLI (now it makes sense). The player then makes commands from that point in the game.

_This leads to the idea_

IF I went the education route, the next logical idea would be to give the players a mean to provide instructions to workers using more interesting programming concepts such as conditional statements. It then becomes a logic and problem solving educative game, instead of a hardcore syntax-based programming game that would not be as interesting and transferable as much (although some bits yes obviously).

Example: The designer pre-designs a fake API, a set of context-based commands such as WEIGHT, TIME, SELF_STAMINA, CHARACTER_CLOSENESS, EXPERIENCE, BATCHES_LEFT, WORK_HOURS. Then a set of "language friendly" predetermined logic statements: IF, ELSE, GREATER THAN, LESSER THAN, GREATER THAN OR EQUAL, LESSER THAN OR EQUAL, EQUAL, THEN, OR, AND, XOR, XAND. Based on regex recognizing these patterns, the player could write commands that combine the context-based commands and the predetermined logic statements ON each individual worker (who would become a designed entity), creating various scenarios in-game based on the worker's personal stats and command history and their consequence.

The process is this: 
The worker runs into some trouble during their work() process. Later after they checkout that day, the player receives an AI-generated log from that worker that specifies (using generic descriptions and placeholder variables) what happened at work. This would not happen all the time, but at some frequency. It could create a backlog of troubles that they ran into in a situation (work, relationship, town, adventure/mission, etc.). The player picks up that log whenever they want, and decides to deal with the log anytime they want. Then, they may send back a reply to the worker which is a set of "suggested commands to try out" (which would literally program them, though, for simplicity). Those suggested commands are the previously defined context-based commands combined with the logic statements. Valid or not, the worker takes the instructions and run them at some point in the future : they report back to the player with how successful it went. If it didn't do anything because the logic was inappropriate, then nothing exceptional happens, but if it did something appropriate, then they may get rewarded by a better outcome. This implies that the AI knows how to get self-feedback from an event in the game, which just means that the "event object" would be able to parse instructions and determine with a weighted probability whether it would alter the previous result (without a player-provided instruction) or not. This could be applied to any situation too : the worker could run into "relationship problems" with a townsfolk (another designed NPC), and thus the player could generate ridiculous "generative" stories with those commands, by each time providing different means to the AI for how to react to the situation/person. This would create a sort of "god programming sims" game.

_Scope withstanding_

These ideas I like personally, but it would take time beyond next week. I would put them aside for now, but implement them later for my portfolio. The idea is that there are endless theme variations of this game that I can create : adventurer's guild, planet jail, monster clan, cub farm (current), etc. etc. Since this may be my last CART class for a while, I will keep these in mind for my personal game design interests. Now then, I've decided to cut on these ideas and focus on the feedback I received for the iteration: I will change the theme to integrate the CLI, close the game loop that I have with the cubs and workers, and provide a more relaxing mode in 3rd person that integrates the CLI and enables dragging cubs and moving them around as the first prototype did, which was more interactive. 

_Addressing Lack of Challenges/Rewards_

Obstacles will be defined as follows: workers need a salary. If the player does not have enough coins to pay these salaries, then they may lose the workers that the invested time and experience in (workers gain experience after each task). That's an undesirable outcome so it's a proper punishment and motivation to maintain enough coins. It also provides motivation to expand coin budget so as to control more workers, to profit faster. The second challenge is to place cubs in the slaughterhouse at the right time (when the cub is "lean enough" / mature enough) to get a better meat produce, with the bonus of placing the cub at the right time on the conveyor belt for extra points. 

I won't have time to do anything else.

_Getting coins_

You can decide to sell the food provided by workers (by specifying sell(food, qty) ) but that means less food for cubs. The player has to manage that so that cubs don't run out of food (they don't die if they do, but lose permanent value in the slaughterhouse process later on).

The other means to get coins is to slaughter the cub and get a meat produce for it. This is essentially a crafting mechanism. The quality of the meat is dictated by food availability for the cub, leanness and fatness, and if they lost any permanent food points during their life.

_Leanness and fatness_

The player can walk in third person to a cub, pick it up, and drop it in two different pens: the leanness pen and the fatness pen. Dropping a cub in the leanness pen will increase the cub's leanness (they consume less food and move around more), dropping a cub in the fatness pen will increase the cub's fatness (they consume more food and move around less). Placing a cub in the leanness pen will require a worker to "train/ranch the cub" more, consuming their own stamina accordingly. Placing a cub in the fatness pen will require a worker to feed the cub more. The player can also manually drop food pieces to either pen, or move cubs around for exercise points.

_Rewards_

- [Instant] Cub meat at the slaughterhouse earns coins based on the value (determined by the cub's stats)
- [Instant] Food can be sold for small amounts of gold just in case
- [Periodic] Workers working earns food periodically
- [Periodic] Workers gain experience after each work task, improving their stats a bit each time

_Sinks_

- Workers need salaries (coins / day)
- Cubs need food (per hour tick)

_Punishments_

- Workers without salary or enough salary (scales with experience?) may leave permanently
- Workers who burn out (not enough stamina rest) can leave permanently
- Cubs that don't eat permanently lose value points in the slaughterhouse crafting game

_Progression variables_

- The worker gains experience at each end of food gathering task
- The worker gains experience at each end of cub leanness or fatness task
- The worker can increase in task processing speed with each experience gain (no level up : just experience points)
- Cubs get dynamically fatter or leaner depending on where they're placed : resting pen, leanness pen, fatness pen.
- Cubs get permanently less valuable if they experience hunger = 0
- Cubs get permanently killed when they are put in the slaughterhouse, with a final value that depends on their last statistics

_Mini-games_

- Placing cubs at the right timing on the conveyor belt yields more points for the meat rating at the slaughterhouse
- Cubs move around fast so the player needs to be agile enough to pick them up

The game loop then repeats itself. 

END OF PROTOTYPE

_Tue, April 13th, 2021_

I added the slaughterhouse features, fixed a lot of bugs with the dragging and collision physics, and overall it was a major update yesterday.
Playing it back feels satisfying to me -- I think it really feels like a simulation if you only play the slaughterhouse features. My goal is to make it seem joined up with the other features like the workers. The design intent and question to ask was, does the player care about the cubs they raise? Since then, the question has changed to, to what extend do players care about the workers and their work on the farm? How do they wish to interact with the workers?

While working on the iterations and the workers' UI, the new name for the game emerged from my unconscious : Android Farm Drama! Along with new concepts... Manage android farmers (since they slide on the ground like creepy robots) and monitor their progress as they do various things on the farm. It's your job to monitor and configure their AI. Can you convince the town's residents that your ANDROID workers (who would have a portrait image sprite and dialogue in the future) are worthy of love? Program their interactions with the town residents to convince everyone...