# Prototype 2: Android Farmer Drama!
"final iteration" journal : https://github.com/SylvainTran/cart315_w2021_prototype2/wiki/Final-Iteration-Design-Journal

# Main points to redress from the previous playtest.

### Clarity

This was a main point raised -- it wasn't certain how cubs were trained at the Training Center. It was also mentioned that there were many steps and it was complex to the live tester. Step-by-step instructions and clear indicators are a priority.

 - Actions taken for clear indicators: Added visual feedback on all major mechanisms such as dragging and dropping. Mouse selection highlights things you can drag. Mouse cursor also changes to a heart-shaped icon over cubs and a red X on non-interactible stuff. Added tutorial dialogue as well. Also added shader feedback on draggable over surfaces such as cub pen surfaces (for training and leanness/fatness, and the factory input trigger of the slaughterhouse).

### Training Process

The goals of the training process were not clear. Why do we have to drag cubs from one pen to the other? What do we gain from it? What do we lose?
It was also mentioned that feedbacks were not entirely distinguishable from dropping cubs to when they are trained (feedback for training occurring).

 - Actions taken for training process clarity: Added a pen that fattens cubs which is more intuitive. The cubs eat food and get fatter there which can increase their produce value (things that are produced by the animal that are non-lethal, such as milk, eggs, etc.). Leanness increases value as well but decreases fat, and requires slaughter.

 - The slaughterhouse feature makes more intuitive sense now in the process as you need to raise animals and then get their meat. (Before that it wasn't clear what selling a cub meant).

### Art

It was mentioned that the art could be more consistent between the main menu and the game.

- Actions taken: I removed the main menu.

### Lack of challenges, rewards

There is no clear game loop for cub training right now. It just happens automatically. (It's not a clicker game though). Adding clear obstacles to make it challenging and rewards for doing an activity in-game is a needed set of features.

- Actions taken: The simulation has a clearer loop now, but a lot of it is left for the player to discover. There are three main resources: Coins, Food and Workers. Coins are used to buy workers and cubs. Food is used to increase the value of cubs. Workers generate food, and cubs eat food. Cubs can be sold for coin through the slaughterhouse. 

# Issues playtesters

Tutorial feedback:

- Playtesters reported some errors with the conversation continue button. I only realized after that there was a secret canvas and background panel disallowing the raycast on the button.
- Two others reported that the tutorial may have been too lengthy, something that I suspected.
- Two people suggested that they wanted to learn as they go.
- The instructions themselves were clear

That said, the sample size is extremely small. I could ask 6 other people and they could answer differently, so it's impossible to tell for sure, other than that it should at least feel like a thinner tutorial.

On a side note, it seems some of my questions were a bit loaded and potentially could lead answers on. There is also the observation that some comments follow on previous' comments, so we may lose a bit of the individual response. A different questioning format may be more advantageous to the developer (e.g., where we can't see other people's comments).

Portrait: It seemed that the tutorial girl npc was a friendly figure which was intended.

# Live playtest

The liver tester commented cubs were replaced into anime girls which wasn't completely my attention (I just searched a stylized asset (anime character) in the asset store and grabbed the first one). I didn't have other models so I duplicated her. The cubs themselves are still in the game but only appear later on. Other than that, he suggested that I make highlight effects and things to see clearly which building is being interacted on. In short, visual feedback. After that, he ran into issues with the continue button not continuing at the right time after an issue. I noted that this was a bad thing to occur and should do something about it. On my end I do get it sometimes, but sometimes not. Basically, it's not perfectly reliable so I need to check a few things. After that he commented that it seemed to be a real game, which was intended. He also said that we don't know what the commands are in specific, of course this is true. I will take more time to make it better.

# Reflections

I did not get a lot of time out of the playtesting session or a lot of playtester feedback issues at the time I'm writing this, so my reflections are based on a very limited observation set. It seemed that most problems arose out of technical issues. It was a really bad timing for the prototyping week in terms of concurrent workload, so a lot of my work arose in the days after last Wednesday.

However, I feel good that I wrote my conversation system and my command line system to a point where it works as I intended but not completely reliably (which is normal for the time I had). I will recuperate these systems and make tools for future projects and iterations, and I got a lot of programming experience which was one of my main goals with this project.

Why did I add the command line interface? The main reason is that of a prototyping need. There were ideas from the first playtesting session that I hadn't had the time to test properly, and implementing them at every stage was impossible with the time I had. The second reason is that I felt like I needed to try that idea with my game.

In terms of addressing feedbacks for prototype 2 in this iteration, I addressed these issues of clarity but in terms of step-by-step instructions. It makes sense, but I think that as some playtesters reported in the issues, the dragging cubs stuff was a bit more intuitive. I knew this would be reported in advance, but I had to explore this venue about the input field. I feel somewhat happy with the decision, although it hasn't come out in a polished way yet! I believe there is potential in it, as most playtesters reported. I don't want to explode the scope either, so I kept it simple : you can have commands to create tasks, dispatch them to workers, have them rest when out of stamina, feed cubs, and train cubs. The rest is just statistics -- workers' work generate food, which allows cubs to eat, and sated cubs can be trained efficiently. Cubs are sold for coins. Coins are spent to buy cubs and workers, and upgrades. Workers can be assigned long or short tasks, and this influences the reward at the end of each batch processing and the final reward. It influences stamina consumption, and workers need stamina to work, so they rest. There may be challenges during work in the form of work events. The satisfaction is to manage multiple workers at the same time efficiently (find a good way to progress is the reward). All these were mentioned in the tutorial or should be made clearly.

END OF PLAYTESTING NOTES AND REFLECTIONS

# Design questions to be answered by the playtest:

The main question really was if the tutorial made things clearer for the player. I wanted to break it down into simple steps to follow,
and I wanted to know if pausing and locking out certain interactions during the tutorial helped, when also supported by a conversation-friendly guide (which is what I spent most of my iteration time doing). A lot of my iteration time was spent making the conversation and tutorial system on top of the command line interface. The first design question for the CLI was to see if it helped me as a developer get into more interesting design ideas for the gameplay loop I was building, and secondly it was to see if the player found it satisfying or if it "threw them off" trying to play with such a feature. All these questions were answered during the playtest successfully.

# Iteration 1 Design Journal

I've decided to address the issues of clarity raised in playtesters' feedback.
I mainly added tutorials for step-by-step instructions and revised it for clarity.
The player now starts at a logical point in the game: where they have to first buy a cub to see what it is they're playing with mainly.
The player starts with a single cub as suggested in the feedbacks. Then I walk the player step-by-step.
I've attempted to make the mini-game at the training centre clearer and refine its workings. Edit: The last concern ended up changing a lot of the design itself, as I felt that dragging cubs around wasn't the right direction. I think I would relay the satisfaction of dragging things to a more minor part of the game.

# Iteration 1 details

I had to find something I personally enjoyed (both as a developer and gamer). I've always had the lingo desire, so as I was struggling to correct or revise many of the problems related to the dragging mechanism, and especially how to make it worthwhile in a coherent gameplay, I realized that I didn't actually care about that level of detail for the things I wanted for the game. The moment-to-moment design is something of a weakness for me. But also I wanted to test out ideas that took the playtesters' feedback into consideration. For example, some reported that they wouldn't design gameplay around dragging the cubs (and some said they loved it). I realized that I didn't actually know why I intended to do that in the first place, but that level of abstraction was merely to "get things done" so that I could check out management related gameplay. 

What I got out of this last iteration was simply that I wanted to make mini-games but in a way that would connect to another level of abstraction in the business management "pipeline" : that is managing workers who would manage your assets. Right now, managing directly your cubs feels more like you're a farmer, so an independent worker. However, one of my main interests was to create an ambience where you're building this company with progressively non-materialistic goals. That is, to create some kind of 'family' warm ambience that would create this sense of zany in the player who is trying to make profits initially (while this is necessary, it would be redirected towards a different goal). 

The dissonance is what I'm after. Obviously, this scope would require a lot of time, so the main challenge for the final deadline is to make it simple enough with those ideas, so that I'm happy with the result. At a minimum, the MVP would include the ideas that I would enjoy playing myself the most : managing some kind of economy or business as some kind of coach, while retaining the satisfaction of building satisfying relationships (...with NPCs). Reference comparisons would be a mix of Fire Emblem: Three Houses, and Harvest Moon. So basically, a very boiled down version of these would be like, you can operate on workers who would operate on your cubs. This means, you could write commands like 'Analiese.work(fields, 8)' meaning that worker would go on to work the 'fields' for 8 hours in-game. Working generates food resources, which you can program the workers to feed the cubs. (This becomes like a natural observation... : feed() to feed all the cubs. Ideally you would have these commands somewhere handy, (a fake API), and then you'd have more interesting commmands like, 'repeat Analiese.work(fields, 8)' to repeat that action every 8 hours. I would restrict the range of commands to very basic opcodes related to the core gameplay, because I only have 2 weeks.

The second main interest was to make some kind of educative 'coding' game out of it. It wouldn't be a straight up real educative thing as I'm not an expert, but it would playfully make use of programming concepts along the way. Making a story or game out of these concepts? Overall, an accessible, playful educative game that would have what I find satisfying in it: writing high level commands/scripts. The idea came from attending a Python workshop where I was impressed by the host showing us an extremely high level of doing things in ML : "train(...args)". That was almost it. That would almost do everything. Geez! It left an impression in my soul. 

Now hopefully I can do something that I can be happy with within the next two weeks : otherwise I don't feel so bad in pursuing the project further (I know this is code for I'll never do it, but I just like these elements personally). Basically when Joachim mentioned LUA (Love2D) and high level scripts, I thought, yeah there's something right in that level of abstraction, for this kind of game actions. I was curious about it, but I have to admit it was also a lot to do with what I don't know how to do currently in Unity. Making it more command-based is both a necessity and an interest.

My iterative questions are in the issues, and they are mostly about how people felt about the tutorials and fake simplified cli. Basically a lot of these changes are directly from the playtesting : people felt it was complicated and hard to understand so I made step by step instructions, with a customized way of pointing out the details that are important at every step (e.g., making a text label appear at the same time as an instruction from the Tutorial Girl that would make use of that was labelled by it, or making a building only clickable when the tutorial instruction says 'Click on the Training Centre now'.). To do that I started working on a customized conversation action system that would just have the stuffs I need (it parses what kind of instruction I want to give it. Other frameworks were too complicated to do what I needed only) on top of the CLI stuff. But now, it's all about making it to the finish line with a completed project. Another inspiration was simply the many code examples in object-oriented programming classes where westudy inheritance and polymorphism with farm animals and bank accounts but it's never applied in a meaningful way right now. The experience of living and making those academic instructions work in a real-time environment was an interesting idea to me.

# First Prototype Playtest Reflections 

From Avery's live playtest:
Avery's main comments were around the complexity of the gameplay. In her words, there are "many steps": I have to train the cubs, sell them, buy more... After analysis, this seems to be a lack clarity in the tutorial and game sequence. I think it isn't really a fundamental game design problem because many steps are what the game is really about in managing a business! Obviously if this is a simulator of a cub farm business, it would require many actions too in real life. (There are many games that are more complex). It may just be that the type of game this presents itself as (lighthearted casual mobile etc.) does not come across as complex hence the reaction. Or, I did not present the information in a clear manner. I think it's a bit as both. In truth I did have a lot of trouble understanding myself what I was trying to do. Presenting the statistics on each cub is certainly interesting to me but for the player, they are trying to understand what they need to do to play CORRECTLY. 

The main point is, the more actions or complexity in each actions, the more demand for clarity on the player's part. This scales correspondingly 1-1.

Since there are no feedbacks on how to play correctly as Amanda pointed out, this is especially hard. As Martin pointed out too, there aren't currently any challenges or obstacles to making the training centre relevant so this is also an important point in making the mini-game of training cubs stimulating and relevant. Fred correctly pointed out that not every player will be interested in the economy side of games--so it's important to balance that aspect out. The target audience though are people who like to manage a little economy so I think they wouldn't mind too much, if it was done properly.

Other playtesters in the issues commented on being interested in the slaughterhouse. I'm definitely going to put time in that feature as it seems to be more intriguing than the training centre (whether because it's not implemented yet or because of how odd it seems to be in comparison with current features).

Mainly, if I picked this game, it should be clear to the player at all stages how they should play the game. The central game loop should be strong. Also, I need to fix that UI scale as it appeared differently on Avery's computer and on mine (I see all the UI, but she didn't).

It seems the art and music were well received for the kind of game this is. The answer to the questions raised about the graphical UI on each building seem to point out that I don't really need them, as the camera zoom was a relatively good idea. It was pointed out that each building could have a sequence of mini-actions basically, an idea I agree with.

# Playtesting notes

So far it looks like the game was OK received. There were comments about the tutorial text on the main menu being out of place stylistically and tactically. I agree. It was a lazy but surefire way of getting the tutorial across.

It seems the most important thing is to make the Slaughterhouse a reality. People so far were curious about it and didn't see a problem with it (it's true that I never said it was a game for children, but after this it definitely won't).

There are also things to implement to really make it worth. The program management and client buy features just weren't worked on enough in the prototype.

Avery mentioned that the cubs looked funny and that it was cool. She also mentioned that the game had many "steps" and was complex in that regard. Jay also interjected that it was necessary to make it clearer.

# Prototype 2
The interest in this project was to create a casual lighthearted themed game. Accessibility, and mobile-oriented gameplay were a focus. This is a "overview" and technical prototype, not a level design prototype. The arching game genre is the management simulator.

## Questions for playtesters:

0. What is your opinion on the choice of the player's POV, atmosphere (music, art style), theme and direction of the gameplay (from what you've deduced so far)? 
1. What do you think about having to interact/click different buildings in order to do things in-game?
2. Should the gameplay around training the cubs be more engaging at the training centre? [Imagine that cubs' stats mattered in 
 a future update] Would the statistics UI information at the bottom (when clicking on a cub) useful in that case and is it presented clearly?
3. Do you envision these buildings' options to have a UI graphical menu that detail the different actions that exist for them or mini-games like at the Training Centre's?
4. How would you feel if the buildings' hypothetical UI were the only way to execute actions, as opposed to how it is now? Comment on the UI that you would feel is most intuitive in this game.
5. What are the gameplay features that you wish you could try the most given the current state of the prototype?
6. What kinds of in-game events would you want to see naturally occur in the in-game calendar?
7. What is your opinion on the role of the player in the naturally occurring economy cycle in-game? Should the player initiate his own trading and purchase of economical goods more, or should they occur independently of the player?
8. Do you enjoy grabbing the cubs and dropping them? Are the FX interesting for that purpose--do they make you feel that a trivial action can be rewarding?
9. Would you want to see more gameplay related to cub grabbing and dropping, in the context of the different buildings' allowed gameplay actions?
10. Would you play this on MOBILE (e.g., your smartphone)?
11. Do you see an accessible and playful management game emerging from this prototype, and do you feel it would be interesting to progress further in the game given the current game loop (see point #3 in the Tutorial in main menu or above)? Finally, if I added the Slaughter House feature, would you continue playing the game? Thanks for playing!

## Build Status
- Prototype 2: Freezed. Moved on to Prototype 3.

## Change Log History
- v0.1 - Later

## Timeline (Prototype 1)
- Project started on February 10th, 2021
- Day 1
Loosely started thinking about prototype 2.
- Day 2
Still not sure. Thinking of either a vending machine puzzle or a light builder animal caretaker simulation game. Or a better combat prototype.
- Day 3
Decided approximately certainly this game will be a vocation training simulator. Added generic scripts from projects 1a, 1b and prefabs to speed up
the workflow.
- Day 4
Started tinkering something.
- Day 5
Project officially named, Momma Cub Club. Rough starting concept defined, started coding and looking into UI stuff.
- Day 6
Was playtest day today. I'll try to wrap up the canvas/input fields database and creation scripts tonight or tomorrow. Got funnier things to test after all!
- Day 7
I didn't do much today!
- Day 8
Same
- Day 9
I worked on the database refactoring.
- Day 10
I added placeholder art, game menu, the cub instanciation and the buildings base scripts
- Day 11
I started working on the training centre part of the game.
- Day 12
Today is the last day. I added a lot of stuff around the core game loop.
- Day 13
Design, code and art freeze. Moved on to Prototype 3.

Iteration 1 :

👍🏼 

Final Iteration Timeline:

_Thurs, April 1st, 2021_

Wrote my post-iteration stuff. I want to tackle the main game loop stuff concerning the CLI

_Wed, Apr 7th, 2021_

I reported playtesters feedback and my own reflections. Starting the final iteration either tonight or tomorrow.

_Thur, Apr 8th, 2021_

I added buying workers functionality through the CLI.