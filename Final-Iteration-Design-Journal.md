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