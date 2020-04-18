# Iteration 1

## Thought Process
Joe and I decided to go with our third prototype moving onward because we felt that it had the most potential and the most depth in terms of design interest on our end. Thus, our efforts for this iteration focused on introducing new mechanics to refine the gameplay experience and to give the player more avenues with which to tackle the game. 

A lot of feedback we received from last week expressed a desire to be better prepared before being swamped with a horde of aggressive enemies. To cater to that desire, we (mostly Joe) implemented a wave based system which gives players some breathing room and a grace window at the beginning where players can get themselves situated. On my end, I had asked some questions about the clarity of information the players were offered and how they perceived it. The answers I obtained were pretty split, with some people saying they liked the minimal approach, while others lamented the lack of clear progress. To counter that, I decided to implement more UI elements that will give players more than enough information. 

## Iteration 1 Design Question
To further dive into the U.I and player experience portion of this iteration's design, this prototype's design question will continue down the same line: How well is the player able to grasp a UI containing more elements that are numerical in value? Would there be better ways to represent these elements?

## Playtest Questions

a. Were you able to keep track of your score and health while playing? If not, why so?

b. How well were you able to ascertain what abilities were available to you by looking at UI while playing?

c. Do you feel like the UI could benefit from indicators other than numbers (such as bars and etc.)

d. Do you feel like the current amount of information you have available is too much or too little? What else, if anything, would you like to see?

## Playtest Feedback

### Eugene's Feedback

a. Because of the pace of the game, I was more focused on my health than on my score.

b. Not that well, I didn't feel like I had time to look at them.

c. I feel like bars for the abilities, with a little pop or glow effect when they get available again, would be beneficial. the number and color was sufficient for the health and score.

d. the amount of available info felt appropriate.

### Harout's Feedback

a. Yeah, I noticed the score right away by reading the text and learned the health, score and perk systems.

b.It was pretty clear, but if it was displayed in another way it would be better since it's taking gameplay space and it's distracting.

c. It could be a solution to the second question!

d. The amount of information is perfect in my opinion.

### Macey's Feedback

a. I was able to look at the UI to keep track of those things. However, it was an interesting choice to have it in the middle of the screen like that.

b. At first, I wasn't sure what any of them meant (other than deflect, which is generally obvious). The 'nuke' cooldown expectedly destroyed everything on the screen (though it was a bit underwhelming for being called 'nuke') and the space cooldown admittedly confused me. I think it's a 360 degree deflect or block of some sort?

I think having a short explanation at the beginning of your abilities is never a bad idea, even if it's just a splash screen the player can click through if they are already aware. Some are intuitive, but not all.

c. Numbers worked fine in terms of understanding! Although bars are graphically a good way to display something that isn't necessarily a binary number (sanity) as well as cooldowns, since the 0's didn't immediately click.

d. I think the current amount of information is just right! It's just possibly the timing and placement of said information that could be tweaked.

### Alex's Feedback

a. Yes, but not as easily as the first version of the game since I wanted to follow also the cooldowns of the power-ups. Maybe do like in MMOs and put the cooldowns at the bottom with pictures or make a health bar so players can focus on their health more.

b. I had to reread every time sadly. It feels like this type of game could be more intuitive with a controller and assign the power-ups to A, B, X or Y with a Xinput controller for example.

c. Yes, absolutely! Like I mentioned above, I think it would be a great idea, since diagrams, bars or simple images can be easier to read than a phrase when you want to check quickly.

d. Its kind of touchy, but the amount of info available is perfect, but it's only the execution of it that changes everything. Since we are talking about the in-game UI, I guess a pause button could be great to allow players to take a breath because there is no instructions screen or game over screen -- it could help take a moment to understand the game and also the information it gives.

### Liu WenYue's Feedback

a. I was not able to keep track of the score and health point for most of the time, it was too stressful so all my attention is on the red monsters when the game starts.

b. The information about the abilities was clearly stated in the UI, I was able to read and understand all the information before the game starts.

c. Definitely! I feel bars with color indications are more helpful than numbers (especially for the cooldown time).

d. I think the UI should also include the information about shooting (left mouse click) and how to navigate the character. Before reading the instructions in the game description, I misunderstood the two waving arms as the medium to catch the red monsters. It would really be helpful if you guys can other information in the UI.

# Feedback Reflections

By reading the feedback to my questions, I can easily see that my design question has been more than answered. Pretty much all of the playtesters who tried the game had an easy time grasping the information that was being thrown at them, but all of them argue that while numbers are fine, different ways of representing them in the UI will definitely be more appealing. Some of the playtesters also brought forward the idea of implementing visual cues such as flashes of light or enlargement of font in order to trigger an instinctual response of "oh, it's ready" without looking directly at it. This feedback makes me think of peripheral vision and what can and what can't be seen within it. Numbers, for example, are definitely a mediocre indication if I want players to focus on the game while still being able to grasp U.I information. On the other hand, bars (such as health bars, for example) could serve as a good peripheral indicator that while a bit more vague than straight up numbers, will allow players to focus on the gameplay itself.

Another concern that was brought up was the placement of the U.I. I will admit that I didn't expect the build to displace the U.I so much as opposed to what I was seeing in the unity editor, but that is still something that I should look at. In fact, I should think of this as a blessing in disguise. If I didn't make this error in placement, I wouldn't have started thinking outside of the box for how I should place information on the screen. Top left was an instinctual response to me as someone who plays a lot of action rpgs like Dark Souls, but that is not the same for everyone else. I definitely want to try another layout in the second iteration.

# Iteration 2

## Thought Process
Joe and I both agreed that we were in the right direction in terms of mechanics and game feel, but a bit lacking in terms of diversity and clarity. To counter that, we decided to add bosses and mini-bosses that would act as skill checks and decided to rework the visuals and U.I outside of the player and enemy sprites. We added a menu which offers the player some lore and clear-cut instructions on how to play the game prior to being thrown in the mix. We also took the red visual scheme to heart and made both our menu and game scene a rust-red that we felt matched the gameplay well. In terms of U.I, we made some separate assets in illustrator and put the elements in less conspicuous places where it would hide less of the screen. 

## Design Question
Does the visual scheme and U.I appearance influence the way the player plays the game? If so, how does it influence their experience exactly?

## Playtest Questions

a. Was the game's visual scheme — from the sprites, to the background and UI elements — appealing to you? If so, what part of it stood out the most (Good or Bad).

b. Do you feel like the excerpt of text (the Case File) in the menu screen influence how you perceived the enemies and your character?

c. Do you feel like the UI elements are consistent throughout the game? If not, what seems to be out of place?

d. Was the cooldowns turning green a good enough visual cue for you to easily grasp that an ability was ready to be used?

e. Did you use abilities freely or did you prefer to save them for when you really needed them?

## Playtest Answers

### Gordon's Answers

a. There very fitting for the tone and atmosphere the game is setting up for.

b. No.

c. They feel consistent.

d. Yes.

e. Save the nuke for when the boss showed up or when their was to many snipers.

### Tiffany's Feedback

a. I liked that the background was dark brown/reddish, but you could still distinguish the characters as well as the white trail of the gun that contrasted against it. I would've liked to see some sort of visual feedback of where my nuke dropped (but everything disappearing gave me an indication that I was using it - in addition to the countdown on the bottom right).

b. The excerpt text was incomplete (though I'm not sure if it was my screen resolution or that it was on purpose.

c. I did not notice any inconsistencies in the UI. However, the right click cooldown (the rightmost one) was cut out of the screen for me.

d. The cooldown turning green was fine, but the number 0 was confusing. I thought it was how many nukes I had in my possessions (0) and thus, I kept looking at the screening trying to find the nuke. Only after I used the first nuke that it was clear to me that it was a cooldown.

e. I tried to only use them when I needed. Part of it was me trying to see how well I could aim (relying only on my gun).

### Liu Wen-Yue's Feedback

a. Yes, I really like the instruction menu (especially the font!) and the background story setting. However, I find the cooldown menu (bottom right) a bit confusing. It took me a while to tell the numbers are the cooldown time for the abilities as they are having the same design as the main score tracker.

b. Definitely, it gives more characteristics to the enemies. I am not sure if it’s intended or it’s my browser’s problem, the case file is incomplete (it ends with "seem enamored with").

c. Yes, they are consistent throughout the game.

d. As I mentioned above, it took me some time to fully understand the cooldown menu. Moreover, half of the deflect menu was cut out.

e. I saved the special abilities for the bosses.

## Feedback Reflections

Most of the playtesters who played the game answered my design question by answering whether or not the text excerpts and visual design influenced the way they viewed and experienced the game. For two of the three people who gave feedback, the little "case file" bit of lore in the main menu helped characterize the enemies as more than simple "mindless" drones that keep swarming you. By knowing that they are "enamored" with the player, it introduces a new element into the mix that potentially makes you second guess shooting them. I especially like moral ambiguity in games, so it would be interesting to further explore such themes in future projects.

In terms of the U.I itself and how consistent and clear it was, I didn't realize I had cut some corners until the playtest feedback came in. Things like elements being cut off too much or having text missing is pretty bad and things I will definitely rectify for the final submission. For the playtester who found the cooldowns unclear, I think that a small indication in the main menu will help out.