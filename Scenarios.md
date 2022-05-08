Navigation:<br>

This Page: **Scenarios**<br>
In This Section:<br>
[4. Uses Cases](Use Cases)<br>
[4i. Actors](Use Cases/Actors)<br><br>

[Home](Home)\
[1. Requirements](Requirements)\
[2. Game and Board Design](Game/Game-and-Board-Design)\
[3. Coding Standards](Coding%20Standards)\
[5. Sequence Diagrams](Sequence Diagrams)\
[6. UML Class Diagram](UML Class Diagram)\
[7. README](https://gitlab2.eeecs.qub.ac.uk/CSC7083-2122/CSC7083-2122-G32/-/blob/main/README.md)\
[8. Training + Useful Resources](Training + Useful Resources)\
[9. Our Kanban Board](https://github.com/orgs/Save-The-Planet-Game/projects/1#column-18318107)

*Scenarios*(<em>Concrete examples of how the system will be used</em>)<br><br>
The following Q&A was undertaken to replicate a business requirements analysis that would identify scenarios that would lead to our use case descriptions.<br>

> 1. **Start A New Game**<br>
 Questions:<br>
 Q. How does the game start?<br>
A.<em>**Player selects starts**</em><br>
 Q. Does the system prompt to start?<br>
A.<em>**Yes**</em><br>
Q. How many players is the minimum?<br>
 A.<em>**2**</em><br>
 Q. Is there a Maximum Number of players?<br>
A.<em>**4 or max of 4 teams**</em><br>
 Q. Do the players use their real names?<br>
A.<em>**No - first names only, unique names with min of 2 and max of 30**</em><br>
 Q. How do players enter their names?<br>
A.<em>**Prompted at start before game begins**</em><br>
 Q.Does the system use the players names?<br>
A.<em>**Yes**</em><br>
 Q. What happens if two players enter the same name? <br>
A.<em>**System will say name taken, need to reenter**</em><br>
 Can a new game be paused?<br>
A.<em>**Investigate - save state**</em><br>
 Q. Does The game wait for players to start<br>
A.<em>**No**<br>
 Q. Does the game timeout if not enough players are available<br>
A.<em>**If leave on start screen will timeout - couple of minutes before quitting**</em><br>
Q. Can we select the number of players? <br>
A.<em>**Yes between 2 and 4**</em><br>
Q. Is there a Non Playable Character<br>
A.<em>**No - 2 and 4 players**</em><br>
 Q. Is there a 'banker' or intermediary system to manage play fairness<br>
 A.<em>**Yes - system for stats**</em><br><br>
 
 

> 2. **Save A Game**<br>
>  Questions:<br>
>Q.  How/Where is the game saved?<br>
> A.<em>**Serialisation - investigate**</em><br>
>  Q.How can a player chose to restart a saved game<br>
> A.<em>**Start game -System prompts user "Do you want to play a new Game? or Do you want to Play a Saved Game?, Press 'N' for new or 'S' for saved"<br>
> A Player can choose to save a game**</em><br>
>  Q. If a player restarts a saved game do all the players from that game have to be present?<br>
> A.<em>**System will not know - so player can play as all 4 people if they want**</em><br>
>Q.  How long is a game saved for?<br>
>A.<em> **30 days or player delete/3 slots to save into**</em><br><br>

> 3. **Take A Turn**<br>
>  Questions:<br>
> Q. When does a turn end?<br>
> A.<em>**Players can either sit on a square and do nothing, spend points or choose to transact with another player. 3 options and can choose one.**</em><br>
>  Q. How many steps are in a turn?<br>
> A.<em>**See above**</em> <br>
>  Q. Required actions: make one change (purchase or development), roll dice and move <br>
>A.<em> **See above**</em> <br><br>


> 4. **Roll The Dice**<br>
> Questions:<br>
>  Q. How long does a dice roll take?<br>
> A.<em>**Takes a few seconds = two dice.** </em><br>
>  Q. How does a dice roll result appear?<br>
> A.<em>**Dice roll 1 + Dice Roll 2 = numbers** </em><br>
> A.<em>**Show total**</em> <br><br>
> A.<em>**Assuming that every time it is a player's turn they have to roll a dice. They cannot skip a turn or otherwise refuse to roll**</em> <br><br>



> 5. **Make A Change To The Board**<br>
> Questions:<br>
> Q. What changes can occur?<br>
> A.<em>**Custodianship of a square + Development of a square**</em><br>
> A. **Community chest/random card - good card/bad card**</em><br>
>Q. How do players ‘see’ what position they are on the board?<br>
> A.<em>**Text based - landed on a square (This belongs to + area + tech develop**</em><br>
> Q. How do players know if they have landed on a specific square after moving?<br>
> A. <em>**The System will prompt the player with information about the square including options to buy, develop or pay some resources to another player. Any payment owed is taken automatically. Any options to buy are passed on to all the players if the first player does not want to buy or invest**</em><br>
>Q. What options appear when a player lands on a square?<br>
> A. <em>**See above**</em><br>
> Q. How do players choose an action to take or an option when they land on a square?<br>
>A. <em> **Text prompt - with available options**</em><br>
> Q. If a player has custodianship of a square how is that flagged? <br>
>A. <em> **Flagged when player lands . Overalll view of everything player own/specific area**<br>
> **Player needs to specify square to develop in that are also player needs to own the whole Field to develop**</em><br>
>Q. If a players now has a majority holding of an environmental technology by taking custodianship of a square how is that signalled?<br>
> A. <em>**Add in titles for most owned e.g Queen of Recycling<br>
> Chart or table that shows percentage of owned.<br>
> Need to think about areas e.g landfills vs recyling plants. Carbon footprint?**<em><br>
>Q. Do players who land on an owned square have options and how are they signalled?<br>
>A.<em>** Land on same area to develop.**</em><br>
>A.<em>** If land on square owned by another player need to give points/money.**</em><br>
> Q. What happens when a player passes "Go"? <br>
> A.<em>**200 points or something similar - something of value**</em><br>
> Q. How does a player purchase a property? <br>
>A.<em>**Need to land on it and have enough points. If do not want/afford offered to another player.*</em><br>
> Q. Can another player buy a property if the original player decides not to? <br> 
>A.<em> **Yes**</em><br>
>Q.  What happens if a player doesn't have enough points to "pay"? <br>
>A.<em> **They can't have it. Offered to someone who has most points/already owns a square of that type etc. If player cannot sell any resources, no points will be removed from game.**</em> <br>
>Q. How does a player buy a property? <br>
>A.<em>**Using point only. Can use resources to buy a square.**</em> <br>
> Q. How does a player develop their property?<br>
> A.<em>**Need to be in area and own WHOLE FIELD.**</em> <br> <br>


> 6. **End Game**<br>
> Questions:<br>
>Q. Is there a points limit game?<br>
>A.<em>**No limit or when others are at zero.Depends on if game mode is being used**</em>. <br>
> Q. Is there a monopoly end point where the board is completely owned?<br>
>A.<em> **If everything is purchase and developed then games ends.**</em> <br>
> Q. Is there a last player standing end - or does the game end when someone loses all points?<br>
>A.<em> **Last player standing who own all resources or if eveything else quits then game ends. <br>
> Game will continue until majority owner.**</em> <br>
> Q. Can players throw in the towel? If so how?<br>
>A.<em> **Yes - can choose to quit and confirm.**</em> <br>
> Q. Can players team up?<br>
>A.<em>** Depends on game mode.**</em><br>
> Q. If there is a team option will points be allocated to a group or an individual<br>
>A.<em>**Team points to whole team**</em><br>
> Q. Can there be a league where points for wins add up over multiple games<br>
> A.<em>**No **</em><br> <br>

> 7. **Stats**<br>
> Questions:<br>
> Q. What stats are displayed?<br>
> A.<em>**Player name + number of resources owned + number of developments<br>
> At start of each go show stats for all players , press key at start of each go if need to see**</em><br>
>Q.  Are the stats constantly visible?<br>
> A.<em>**If everyone makes it round board once then all stats shown. Scoreboard/ranking system 
> Shown unowned. <br>
> Stats not constantly visible.**</em><br>
> Q. Do we need to show what properties are owned, and in what state of development? <br>
> A.<em>**Tied into overall points. Will depend on if they own whole field. e.g player 1 owns all recycling field and 1 development.**</em><br> <br>

[Home](Home)\
[1. Requirements](Requirements)\
[2. Game and Board Design](Game/Game-and-Board-Design)\
[3. Coding Standards](Coding%20Standards)\
[4. Uses Cases](Use Cases)\
[4i. Actors](Use Cases/Actors)\
[5. Sequence Diagrams](Sequence Diagrams)\
[6. UML Class Diagram](UML Class Diagram)\
[7. README](https://gitlab2.eeecs.qub.ac.uk/CSC7083-2122/CSC7083-2122-G32/-/blob/main/README.md)\
[8. Training + Useful Resources](Training + Useful Resources)\
[9. Our Kanban Board](https://github.com/orgs/Save-The-Planet-Game/projects/1#column-18318107)
