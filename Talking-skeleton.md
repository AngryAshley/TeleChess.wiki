### Requirements
* 2x Simulated chessboard on microcontroller
* Server

### Description
Two chessboards can communicate through a server. The server supports multiple chessgames at the same time.

Optional: Chessboards can verse a chess engine


Board will send a move to the server. the server will send a notification of the move and details over to the opponent's board and it will be processed locally. 
Server will check for legal moves