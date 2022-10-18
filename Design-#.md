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

To ensure compatibility with chess engines and to make the messages as short as possible, we choose to use a prefix for commands, namely '.', a character that does not appear in the PGN standard.

Game moves (For example, QxB3) will be sent over the network as-is, since they will be the most common message. Commands will be sent over the network prefixed with a '.', for example: ".new 127.0.0.1 classic 240 white" Arguments will be space-separated, unless otherwise noted.