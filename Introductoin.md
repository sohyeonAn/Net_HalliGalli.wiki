# 1.Introduction

***
## 1.1 Contents

***
* Basic rules are similar to original halli-galli. it have **extra rules** like combo and **items** like hidden card.
And **ranking system** motivates player. 
* Item (auot,change,secret card) and Combo System increase the fun
 


***
## 1.2 Technology

***
* **DB** for ranking system and login include your profile.
* **Java Socket** for enjoying game and chatting with other player.
* **Swing** for implementing UI.
* **Delay that made by server communication** : Each clients run the timer. When client rings the bell, client sends the time to server. If server receives the right value, server waits some times and compares the time of clients. And server response to all clients the result.
* **Delay that made by card flipping** : All client save the list of cards. And clients flip the card of players without  server communication. Because players card flipped per some seconds. 

 
***
## 1.3 Timeline

***
10/28 ~ 11/06 game code completion.

11/07 ~ 11/13 UI for game play, DB(log-in)

11/14 ~ 11/25 Additional function(Items, Rank, Game-mode), UI Implement.

11/26 ~ 12/08 Test & Bug fix