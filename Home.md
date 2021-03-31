# Iteration 1 Design Journal

I've decided to address the issues of clarity raised in playtesters' feedback.

I mainly added tutorials for step-by-step instructions and revised it for clarity.

The player now starts at a logical point in the game: where they have to first buy a cub to see what it is they're playing with mainly.

The player starts with a single cub as suggested in the feedbacks. Then I walk the player step-by-step.

I've attempted to make the mini-game at the training centre clearer and refine its workings.

The next iteration would be to add the slaughterhouse and make the overall game more playable from end to finish.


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