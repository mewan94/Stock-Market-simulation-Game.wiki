# Bank API
https://sm-bank.herokuapp.com/api/

### New account

url: /player

type: POST

params: 
```
{
	"name": "pubudu"
} 
```

response:
```
"eyJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoic2RmZCIsImJhbGFuY2UiOjEwMDB9.Cd7O7sFkCPf3lxDDc4KLUhSc6kOFEz_z69SKSX7F2Yw"
```

### Check balance

url: /player/{playername}

type: GET

response:
```
{
	"name": "palyername",
	"balance": 1000
}
```

### Withdraw Money

url: /player/transaction

type: POST

params: 
```
{
	"token": "eyJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoicHVidWR1IiwiYmFsYW5jZSI6MTAwMH0._KLE4MbboDLflB9ACD4xE4-GWGCm0-DX2z528rBXkZA",
	"type": "withdraw",
	"amount": 500
}
```

response: 200 OK

### Deposit Money

url: /player/transaction

type: POST

params: 
```
{
	"token": "eyJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoicHVidWR1IiwiYmFsYW5jZSI6MTAwMH0._KLE4MbboDLflB9ACD4xE4-GWGCm0-DX2z528rBXkZA",
	"type": "deposit",
	"amount": 500
}
```

response: 200 OK


# Game API
https://sm-stockmarket.herokuapp.com/api
 
### Create Game

url: /game

type: POST

params: 
```
{
	"token": "eyJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoicHVidWR1IiwiYmFsYW5jZSI6MTAwMH0._KLE4MbboDLflB9ACD4xE4-GWGCm0-DX2z528rBXkZA"	
}
```

response:
```
{
	"playerList": [
		"pubudu"
	],
	"stocks": [
		{
			"name": "ABC",
			"sector": "sector1",
			"price": 200
		},
		{
			"name": "BCD",
			"sector": "sector1",
			"price": 200
		},
		{
			"name": "CDE",
			"sector": "sector2",
			"price": 200
		}
	],
	"gameAdmin": "pubudu",
	"gameID": "ti4m7l"
}
```

### Get Game Details

url: /game/{gameid}

type: GET

response:
```
{
	"playerList": [
		"pubudu"
	],
	"stocks": [
		{
			"name": "ABC",
			"sector": "sector1",
			"price": 200
		},
		{
			"name": "BCD",
			"sector": "sector1",
			"price": 200
		},
		{
			"name": "CDE",
			"sector": "sector2",
			"price": 200
		}
	],
	"gameStarted": false,
	"gameEnded": false,
	"turn": -1,
	"gameAdmin": "pubudu",
	"gameID": "43j5xo"
}
```

### Join Game

url: /game/{gameid}

type: POST

params: 
```
{
	"token": "eyJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoibWV3YW4iLCJiYWxhbmNlIjoxMDAwfQ.1DvmzLQ9VqTaizbhJi8jTvRfTnjU1_8eOYnIAjKpjzA"	
}
```

response:
```
{
	"playerList": [
		"pubudu",
		"mewan"
	],
	"stocks": [
		{
			"name": "ABC",
			"sector": "sector1",
			"price": 200
		},
		{
			"name": "BCD",
			"sector": "sector1",
			"price": 200
		},
		{
			"name": "CDE",
			"sector": "sector2",
			"price": 200
		}
	],
	"gameAdmin": "pubudu",
	"gameID": "flb1tn"
}
```

### StartGame

url: /game/{gameid}/start

type: POST

params: 
```
{
	"token": "eyJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoibWV3YW4iLCJiYWxhbmNlIjoxMDAwfQ.1DvmzLQ9VqTaizbhJi8jTvRfTnjU1_8eOYnIAjKpjzA"	
}
```

response: `200 OK`

*only game admin can do this 

### Get Stocks

url: /game/{gameid}/stocks

type: POST

params: 
```
{
	"token": "eyJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoibWV3YW4iLCJiYWxhbmNlIjoxMDAwfQ.1DvmzLQ9VqTaizbhJi8jTvRfTnjU1_8eOYnIAjKpjzA"	
}
```

response:
```
[
	{
		"name": "ABC",
		"sector": "sector1",
		"price": 200
	},
	{
		"name": "BCD",
		"sector": "sector1",
		"price": 200
	},
	{
		"name": "CDE",
		"sector": "sector2",
		"price": 200
	}
]
```

# Broker API
{{ url }}/api
 
### Buy Stocks

url: /broker/buy

type: POST

params: 
```
{
	"token": "eyJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoicHVidWR1IiwiYmFsYW5jZSI6MTAwMH0._KLE4MbboDLflB9ACD4xE4-GWGCm0-DX2z528rBXkZA"	,
	"gameid": "rbpwve",
	"stock": "NATIONAL DEVELOPMENT BANK PLC",
	"amount": 3
}
```

response: 200
```
{
	"name": "mewan",
	"balance": 465
}
```

### Sell Stocks

url: /broker/sell

type: POST

params: 
```
{
	"token": "eyJhbGciOiJIUzI1NiJ9.eyJuYW1lIjoicHVidWR1IiwiYmFsYW5jZSI6MTAwMH0._KLE4MbboDLflB9ACD4xE4-GWGCm0-DX2z528rBXkZA"	,
	"gameid": "rbpwve",
	"stock": "NATIONAL DEVELOPMENT BANK PLC",
	"amount": 3
}
```

response: 200
```
{
	"name": "mewan",
	"balance": 1000
}
```



---

# Template
{{ url }}/api

### Title

url: /game

type: POST

params: 
```

```

response:
```

```