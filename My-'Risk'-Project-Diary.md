Day 1
-----

My first Day in the project, I organized myself with informations about the game and made some notes about my goals, motivation and already saved some thoughts about the game.

I will code the game in Python and will use PyCharm as IDE.

My code docstrings will be compatible to sphinx, so I can use this for my documentation.


Day 2
-----

Today I made a project in PyCharm and filled it with some files. Right now, there are just empty files in this project, because I am writing all my thoughts on the paper and try to understand the whole thing about charts and my own words.

When I think my notes are correct, I will post it here later.

See you soon


Day 3
-----

Yesterday I printed out the whole rules of the game, because I reaalized that I missed some important rules in my thoughts. So I read the whole rulebook today and made a technical summary about the beginning, the game play and the different rules. Now I have a great overview about the game and have already some thoughts about the required parts in the implementations and algorithms.

Have a nice day and a long weekend :)


Day 4
-----

Have a nice start into the week. Today I collected all my information together and thought about the technologies I will use. For example, there are 42 country and 14 goals cards. The content of the cards is everytime the same. So I would load them from a JSON file and how should be the first version of the game. I think for the beginning I will start and handle the game about the console. With 6 countries on 2 continents.

A documentation about my thoughts and about my summary about the game will coming soon.

Tomorrow I will start with the implementation with parts of the game.


Day 5
-----

Today I started to implement a few things. Just for the cards but its a beginning. Add 2 JSON-Files for the regions and the goals cards. Now I just need a to read it and initialize that.

Tomorrow I will load all cards into the game and after this, I will implement the regions, continents and map.


Day 6
-----

Hello :-). Let the coding begin. I implemented some thoughts about the cards, but I realized very fast that I wanna see what my code can do. So I added the map structure with region, continents and world for the goal that I can simulate an easy fight in console very soon.


Day 7
-----

Welcome Back!!! With new motivation I started with the end of yesterday and fixed a check-method in continents-class. After this, I wrote an unittest for this, because I wanted to know that I did it right. Finally it worked all successfully, so I could continue with my goal to simulate a fight. I implemented the region, continent and world. The world should be the instance with u can candle all regions, continents and world himself. For this reason, I implemented a world factory so u handle the whole world with one world instance. After this I just created the BattleManager and wrote some thoughts of methods in the class but without code. I will continue at the latest on monday. Wish U all a nice weekend!!!


Day 8
-----

Hi. My plan today was to make progress with the BattleManager. My goal for the next days is to simulate a little fight. In first case one region against another in a dice battle. The second case should count the units of the region and the third case should be a battle with fighting, losing units and conquering regions. For reaching my goals, I created a dice method which returns two lists, one list with the dice results of the attacker and one with the result of the defender. This method is dynamic so that u can give the number of dice of each side. Besides, the method returns a reverse sorted list, so that u can easily calculate the casualties of each side. This will be my next step. For making sure, that my code works, I am writing unittest next to the code.


Day 9
-----

Good morning. Yesterday I finished the dice roll method and fixed some mistakes in my code. So today I wanted to continue to reach my goals. So implemented the calculation method to determine the casualties of a fight. For this, I used the 2 lists which returns the dice battle between attacker and defender. This method worked exactly as I wanted. I wrote an unittest for this to finish it. So my next would be to decrease the units of the region. So  I can do that, I need access to the region object and that is currently my biggest problem, I guess. My idea is to create a method in my world object to determine the correct region object and return it. Today I implemented such a method and wrote an unittest for that. But this worked not as I want. Tomorrow I will investigate the problem and hope to fix it soon. Have a nice day!!