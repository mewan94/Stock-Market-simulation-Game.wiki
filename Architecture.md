# 🚀 The Microservices Architecture

![mars-architecture](https://user-images.githubusercontent.com/3397619/40586267-cb375c54-61dd-11e8-8140-1596ec538ce5.jpg)

During Sprint 1 and 2 our main effort will be spent on Player, Broker, Bank and Stock Market Services.
Each of these will be independent services exposing (and/or) consuming REST API endpoints.

## 📈 Stock Market
Manages games and stock market simulation
Has the ability to run concurrent games. Each _game_ is a _simulation_ containing _players_ and _stocks_

- POST /games
  - The user in the token is set as the game admin
  - Returns a gameId
- POST /games/{gameId}
  - Joins the given game
- POST /games/{gameId}/start
  - Start the game. Only admin player can do this
- GET /games/{gameId}
  - Returns current turn
- GET /games/{gameId}/stocks
  - Returns a list of stocks and their prices in the current turn

## 💰 Bank 
Manages player accounts and their money
An account will have a balance and their transaction history
Transaction = turn, type(deposit/withdraw), sender/receiver, amount

- POST /player
  - Creates a new player and sends a JWT
    -- request { name: 'Player Name' }
    -- response JWT token 200
- POST /transaction
  - Creates new transaction. Request should mention player, type and all other details
- GET /player
  - Returns account balance

## 💼 Broker

Manages players stocks, buys and sells on behalf of the player
Player account consist of portfolio and transaction history
Transaction = turn, type(buy/sell), stock, quantity, price

- POST /account
  - opens a new trading account
  - should provide gameId
- POST /transaction
  - Does buy or sell
- GET /account
  - returns portfolio of the user
- GET /stocks
  - returns stock prices list


## 🎮 Player

React App that provides the interface to end user
Functionalities
- /play/{gameId}
  - Main game UI
- /account
  - Bank account and trading account information
- /suggestions
  - Suggestions provided by analyst(maybe we can move this to game page)
- /results
  - Display scores and other game info
- /help
  - Shows game instructions
- Note: These may not be the exact routes. Rather these provide guidelines for UI functionalities. Responsible team can adapt these as required.

## 🚧 Analyst

## 🚧 AI Player
----