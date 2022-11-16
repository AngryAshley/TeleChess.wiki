# User Experience

## Singleplayer Mode
The board will allow for singleplayer games to be played as well, if no friends or family are available for a game.
The Singleplayer mode will have two distinct modes: Online and Offline.

### Online mode

Online singleplayer will be relatively simple to implement. The server will offer clients which are connected to a chess engine. This could be any CLI engine, but we prefer Stockfish. We could have the server offer multiple kinds of engines at once. Some may prefer Stockfish while others may want to play against Hiarcs or Rybka.
The player can choose which engine they want to be matched with and at which ELO they want the engine to run. The server then sets up an engine client and connects it to the same game as the player who requested it. 

### Offline mode

In some situations, one might not have internet but would still like to play a game of chess against a virtual opponent. We want to implement an offline chess engine by writing one directly inside the code of the microprocessor. We will be using MicroMax 4.8 for this, a well known microcontroller-oriented engine with an estimated ELO of 2400. This is the only ELO level the engine can run at, thus setting the strength will not be possible in offline mode.
The board should check its connection to both the internet and the TeleChess server on startup. If either of the connections is broken, the board will display a message about this and ask the user if they want to start a game in offline mode. If the user acknowledges, a game will start against MicroMax.


# System

## Subsystems

### Server

### TeleChess board

## Hardware

## Interrelationships

# Program Flow

## Events

### Server

### TeleChess board
1. 

## State Diagrams

### Server

### TeleChess board



# Class Diagram
## Server Class Diagram Version 1
![image](https://user-images.githubusercontent.com/60743089/193829592-c48aef4a-9794-4dc6-9769-e9f6f40db027.png)

# Modules and Interrelationships


# Communication Protocols
Because the main objective of the network is to communicate chess moves, this should be its priority. Beyond this, the network must also be able to convey administrative messages, like starting a new game, communication board setup and establishing the rules.

To ensure compatibility with chess engines and to make the messages as short as possible, we choose to use a prefix for commands, namely '$', a character that does not appear in the PGN standard.

Game moves (For example, QxB3) will be sent over the network as-is, since they will be the most common message. Commands will be sent over the network prefixed with a '$', for example: "$Make White classic [240] " Arguments will be space-separated, unless otherwise noted.


After a meeting we came up with all the possible commands with its parameters:

 --> To server,
 <-- From server
* --> Logon {UserID}
* --> Logoff 
* <-> Keepalive
* --> Join {UserID}
* --> Join random {ELO} {Ruleset}
* --> Make {Host color} {Ruleset} [Time Control]
* --> GameAction {action*}
* <-- Status {WhiteClock} {BlackClock} {PlyNo} {PauseState} {CheckState}
* <-- GameEnd {Reason**} 
* <-- Response {Code***} [Msg]
* <-> Fen {FenString}

\* Resign, Drawoffer, DrawDecline, Pause, Resume

\** Draw, Resign {color}, Mate {color}, ResignTime {color}, 50MoveRule {color}, RepetitionRule {color}, Disconnect {color}

\*** Generic ACK, Generic NAK, Generic Error, Illegal Move, No game Found, Opponent disconnected, Player Joined

To reduce traffic, we intend to combine all possible combinations of Game end reasons and Colors into a single message byte. The same will be done for response messages
