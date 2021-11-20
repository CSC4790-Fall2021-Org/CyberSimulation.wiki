Welcome to the CyberSimulation wiki!

**Test Scenarios:**
| Test | Expected Result | Result
| --- | --- | --- |
| Click "shuffle cards" | New scenario request sent | Success |
| Click "shuffle cards" | cards only drawn once per day | Success |
| User selects dialogue option | Entry sent to backend | Success |
| User Selects Card | Respective money subtracted from total | Success |
| User Selects Card | card GameObject removed from scene and parent set to null | Success |
| User Selects Card | card's name added to usedCards array | Success |
| Click end round button | Cards removed from scene and added back to list | Success |
| Click end round button | Round summary results displayed | Success |
| Click end round button | Day counter incremented | Success |
| New game started | random scenario pulled from csv | Success |


**Risks & Mitigation Plans:**
* Malicious individuals stealing our user’s stored personal information when they are playing our game
   * Avoid to collect any information about our users; our game does not have any benefit from knowing our user’s identity
* Not having sufficient time to complete the entire scope of our project
   * Team members must be held accountable for their tasks and commit to catching up if they fall behind
* Poor performance - once the project is ready for testing, the testers need to ensure a good user experience, otherwise the final product will not be usable
   * Each team member needs to be testing their portion of the project and using optimal coding techniques

**Modelstorming Diagram:**
![](https://cdn.discordapp.com/attachments/831271218119311440/886715652784664606/Screen_Shot_2021-09-12_at_4.50.24_PM.png)

**Feedback Responses:**
* Will this game teach you about cybersecurity?
Yes, each card will have detailed descriptions of the measures to prevent attacks. As the user plays through the random game scenarios, they will learn what tactics are effective. If they do not internalize the cybersecurity descriptions, then they will not be able to pick the correct card, lose more money, and will ultimately lose the game.

* Will there be different difficulty levels?
Currently, our priority is to create the main gameplay features and we might add difficulty levels in the future. This difficulty could be implemented in giving the user more cards, which will force them to consider more options. We also will consider implementing a steeper cost for mistakes in higher difficulty levels. If you make a few mistakes, then you will lose enough money, resulting in a game over.
 
* Do you have to create scenarios in addition to designing the main game?
Yes, we will create around 20 different scenarios, 10 of which will be randomly presented to the user. We will need to balance the cards and the cybersecurity threat to create an enjoyable, fair, but still challenging experience to the player.

**Prototype Scope:**
The user will given 5 random cards and will be presented with a random scenario chosen from a list of 20 possible attacks. After the back-end of the cards is developed, the scenarios will be able to be randomized. The project is currently hard-coded and does not allow for this feature. 

**Tech Stack:**
Unity

**Release 1 Retrospective:**
* What went well?
    * Our scope was feasible and we were able to successfully accomplish our goal within the allotted time.
    * The release 1 demo was positively received by the class and we were able to provide clarifications about the direction of our project.
* What could be improved?
    * We could have expanded our scope to include completing more work on our project; we finished our release 1 goal relatively early.
