
## Play chess over long distance with a real chessboard
![telechess](https://user-images.githubusercontent.com/60743089/188624063-4af9b819-3663-40f2-a8e3-02160c3fe1eb.png)

## Why this Idea
The TeleChess board is for people who like to play chess but have no friends nearby and still want to play with physical pieces

## How does it Work
Making a remote chess board comes with its fair share of problems you need to solve. See header [Problems we need to solve](#Problems-with-possible-solutions). If we solve these problems we can create a successful project. 
The plan is to move the chess pieces using a CoreXY system to move an electromagnet underneath the board. The Chess pieces will have a neodymium magnet attached in them for the electromagnet to grab on to. By turning on the electromagnet you can "grab" one of the pieces and move it by using the CoreXY system. The presence of pieces will be detected using HALL Effect Sensors under each of the chess board fields. Detecting the presence of the pieces also allows us to resolve moves made on the board, allowing for a completely seamless playing experience; the board "feels" which move you make and responds to it all by itself.

## Alternatives

An alternative to using a CoreXY gantry and physical board would be using an LCD display.

## Problems with possible solutions
* How do we move a chess piece without touching it?
* What size does the chess board need to be?
* What microcontroller are we going to use?
* What chess engine are we using for singleplayer?