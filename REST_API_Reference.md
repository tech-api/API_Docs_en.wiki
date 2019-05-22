> Important: For full request format, please refer to [API Request and Response Format](https://github.com/Biboxcom/API_Docs_en/wiki/REST_Request_Response), the following API interface description is not full. 

**Table of Contents**

- [Market Quotation(apikey is not necessary)](#market-quotationapikey-is-not-necessary)
  - [Network testing](#network-testing)
  - [View trading pair](#view-trading-pair)
  - [View K line](#view-k-line)
  - [View the market quotation of all tokens](#view-the-market-quotation-of-all-tokens)
  - [View market quotation of a single token](#view-market-quotation-of-a-single-token)
  - [View the depth of the market](#view-the-depth-of-the-market)
  - [View trading record history](#view-trading-record-history)
  - [View the market ticker](#view-the-market-ticker)
  - [The trade parameter specification](#the-trade-parameter-specification)
- [Users Asset Information (needs apikey)](#users-asset-information-needs-apikey)
  - [Common account asset](#common-account-asset)
  - [Deposit](#deposit)
  - [Withdraw](#withdraw)
  - [Deposit history list](#deposit-history-list)
  - [Withdraw history list](#withdraw-history-list)
  - [Query token config](#query-token-config)
  - [Withdrawal information](#withdrawal-information)
- [Transaction(Needs apikey)](#transactionneeds-apikey)
  - [place an order](#place-an-order)
  - [cancel an order](#cancel-an-order)
  - [The current order list](#the-current-order-list)
  - [The order history](#the-order-history)
  - [The order](#the-order)
  - [The dealed order history](#the-dealed-order-history)


## Market Quotation(apikey is not necessary)
### Network testing
* GET https://api.bibox.com/v1/mdata?cmd=ping
* POST https://api.bibox.com/v1/mdata

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | -------- | ----------- |

POST request method: ping

The description of return result
```
{
    "result": {}, //Test succeed
    "cmd":"ping"
}
```

Example
```
// Request
{
    "cmd": "ping"
    "body": {}
}

// Response
{
    "result": {},
    "cmd":"ping"
}
```

### View trading pair
* GET https://api.bibox.com/v1/mdata?cmd=pairList
* POST https://api.bibox.com/v1/mdata

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |

POST request method: api/pairList

The description of return result
```
{
    "result":[
        {
            "id":1,// pair id
            "pair":"BIX_BTC" // pair symbol
        },
        {
            "id":2,
            "pair":"ETH_BTC"
        }
    ],
    "cmd":"api/pairList"
}
```
Example
```
// Request
{
    "cmd": "api/pairList"
    "body": {}
}

// Response
{
    "result":[
        {"id":1,"pair":"BIX_BTC"},
        {"id":2,"pair":"ETH_BTC"}
    ],
    "cmd":"api/pairList"
}
```

### View K line
* GET https://api.bibox.com/v1/mdata?cmd=kline&pair=BIX_BTC&period=1min&size=10
* POST https://api.bibox.com/v1/mdata

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| pair     | true  | string | Trading pair    |       | BIX_BTC, ETH_BTC, ... |
| period     | true  | string | K line period    |       | '1min', '3min', '5min', '15min', '30min', '1hour', '2hour', '4hour', '6hour', '12hour', 'day', 'week' |
| size     | false  | integer | how many   |   1000    | 1-1000 |

POST request method: api/kline

The description of return result
```
{
    "result":[
        {
            "time":1512660420000, // Timestamp
            "open":"0.00586568",  // Opening Price
            "high":"0.00586568",  // The highest price
            "low":"0.00586568",   // The lowest price
            "close":"0.00586568", // Closing Price
            "vol":"0"             // Trading Volume
        },
        {
            "time":1512660480000,
            "open":"0.00586568",
            "high":"0.00586568",
            "low":"0.00586568",
            "close":"0.00586568",
            "vol":"10"
        }
    ],
    "cmd":"api/kline"
}
```
Example
```
// Request
{
    "cmd": "api/kline"
    "body": {
        "pair": "BIX_BTC",
        "period": "1min",
        "size": 10
    }
}

// Response
{
    "result":[
        {
            "time":1512660420000,
            "open":"0.00586568",
            "high":"0.00586568",
            "low":"0.00586568",
            "close":"0.00586568",
            "vol":"0"
        },
        {
            "time":1512660480000,
            "open":"0.00586568",
            "high":"0.00586568",
            "low":"0.00586568",
            "close":"0.00586568",
            "vol":"10"
        }
    ],
    "cmd":"api/kline"
}
```

### View the market quotation of all tokens
* GET https://api.bibox.com/v1/mdata?cmd=marketAll
* POST https://api.bibox.com/v1/mdata

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |

POST request method: api/marketAll

The description of return result
```
{
    "result":{
        "id":4,
        "coin_symbol":"BIX",            //Trading Token
        "currency_symbol":"BTC",        //Pricing Token
        "last":"0.00002704",            //24h the lastest price
        "high":"0.00003480",            //24h the highest price
        "low":"0.00001951",             //24h the lowest price
        "change":"+0.00000715",         //24h price change
        "percent":"+35.95%",            //24h price change percentage
        "vol24H":"641954",              //24h Trading Volume
        "amount":"16.55",               //24h Trading Amount
        "last_cny":"1.84",              //The lastest price equivelant to CNY
        "high_cny":"2.37",
        "low_cny":"1.33",
        "last_usd":"0.27",              //The lastest price equivalent to USD
        "high_usd":"0.35",
        "low_usd":"0.19"
    },
    "cmd":"api/marketAll"
}
```
Example
```
// Request
{
    "cmd": "api/marketAll"
    "body": {}
}

// Response
{
    "result":[
        {
            "id":4,
            "coin_symbol":"BIX",
            "currency_symbol":"BTC",
            "last":"0.00002704",
            "high":"0.00003480",
            "low":"0.00001951",
            "change":"+0.00000715",
            "percent":"+35.95%",
            "vol24H":"641954",
            "amount":"16.55",
            "last_cny":"1.84",
            "high_cny":"2.37",
            "low_cny":"1.33",
            "last_usd":"0.27",
            "high_usd":"0.35",
            "low_usd":"0.19"
        },
        {
            "id":5,
            "coin_symbol":"ETH",
            "currency_symbol":"BTC",
            "last":"0.04341296",
            "high":"0.04884176",
            "low":"0.04321405",
            "change":"-0.00047878",
            "percent":"-1.09%",
            "vol24H":"86",
            "amount":"3.77",
            "last_cny":"2950.87",
            "high_cny":"3319.88",
            "low_cny":"2937.35",
            "last_usd":"432.60",
            "high_usd":"486.70",
            "low_usd":"430.62"
        }
    ],
    "cmd":"api/marketAll"
}
```

### View market quotation of a single token
* GET https://api.bibox.com/v1/mdata?cmd=market&pair=BIX_BTC
* POST https://api.bibox.com/v1/mdata

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| pair     | true  | string | Trading pair    |       | BIX_BTC, ETH_BTC, ... |


POST request method: api/market

The description of return result
```
{
    "result":{
        "id":4,
        "coin_symbol":"BIX",            //Trading Token
        "currency_symbol":"BTC",        //Pricing Token
        "last":"0.00002704",            //24h the lastest price
        "high":"0.00003480",            //24h the highest price
        "low":"0.00001951",             //24h the lowest price
        "change":"+0.00000715",         //24h price change
        "percent":"+35.95%",            //24h price change percentage
        "vol24H":"641954",              //24h Trading Volume
        "amount":"16.55",               //24h Trading Amount
        "last_cny":"1.84",              //The lastest price equivelant to CNY
        "high_cny":"2.37",
        "low_cny":"1.33",
        "last_usd":"0.27",              //The lastest price equivalent to USD
        "high_usd":"0.35",
        "low_usd":"0.19"
    },
    "cmd":"api/market"
}
```
Example
```
// Request
{
    "cmd": "api/market"
    "body": {
        "pair": "BIX_BTC"
    }
}

// Response
{
    "result":[
        {
            "id":4,
            "coin_symbol":"BIX",
            "currency_symbol":"BTC",
            "last":"0.00002704",
            "high":"0.00003480",
            "low":"0.00001951",
            "change":"+0.00000715",
            "percent":"+35.95%",
            "vol24H":"641954",
            "amount":"16.55",
            "last_cny":"1.84",
            "high_cny":"2.37",
            "low_cny":"1.33",
            "last_usd":"0.27",
            "high_usd":"0.35",
            "low_usd":"0.19"
        }
    ],
    "cmd":"api/market"
}
```

### View the depth of the market
* GET https://api.bibox.com/v1/mdata?cmd=depth&pair=BIX_BTC&size=10
* POST https://api.bibox.com/v1/mdata


Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| pair     | true  | string | Trading pair    |       | BIX_BTC, ETH_BTC, ... |
| size     | false  | integer | how many   |   200    | 1-200 |


POST request method: api/depth

The description of return result
```
{
    "result":{
        "pair":"BIX_BTC",
        "update_time":1510983122681,
        "asks":[                            //The depth of sellers
            {
                "price":"0.008654",         //The price of pending order
                "volume":"200.9123"         //The price of pending orders
            }
        ],
        "bids":[                            //The depth of buyers
            {
                "price":"0.008596",         //The price of pending order
                "volume":"18.54306495"      //The price of pending orders
            },
            {
                "price":"0.00859289",
                "volume":"40.13567123"
            }
        ]
    },
    "cmd":"api/depth"
}
```
Example
```
// Request
{
    "cmd": "api/depth"
    "body": {
        "pair": "BIX_BTC"
    }
}

// Response
{
    "result":{
        "pair":"BIX_BTC",
        "update_time":1510983122681,
        "asks":[                            //The depth of sellers
            {
                "price":"0.008654",         //The price of pending orders
                "volume":"200.9123"         //The volume of pending orders
            }
        ],
        "bids":[                            //The depth of buyers
            {
                "price":"0.008596",         //The price of pending orders
                "volume":"18.54306495"      //The volume of pending orders
            },
            {
                "price":"0.00859289",
                "volume":"40.13567123"
            }
        ]
    },
    "cmd":"api/depth"
}
```


### View trading record history
* GET https://api.bibox.com/v1/mdata?cmd=deals&pair=BIX_BTC&size=10
* POST https://api.bibox.com/v1/mdata

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| pair     | true  | string | Trading pair    |       | BIX_BTC, ETH_BTC, ... |
| size     | false  | integer | how many   |   200    | 1-200 |


POST request method: api/deals

The description of return result
```
{
    "result":[
        {
            "pair":"LTC_BTC",
            "price":"0.008601",                 //Trading price
            "amount":"24.12584739",             //Trading amount
            "time":"1512721748000",             //Trading time
            "side":2                            //Taker trading side 1-Buy, 2-Sell
        },
        {
            "pair":"LTC_BTC",
            "price":"0.008611",                 //Trading price
            "amount":"24.23584739",             //Trading amount
            "time":"1512721748000",             //Trading time
            "side":2                            //Taker trading side 1-Buy, 2-Sell
        }
    ],
    "cmd":"api/deals"
}
```
Example
```
// Request
{
    "cmd": "api/deals"
    "body": {
        "pair": "LTC_BTC"
    }
}

// Response
{
    "result":[
        {
            "pair":"LTC_BTC",
            "price":"0.008601",                 //Trading price
            "amount":"24.12584739",             //Trading amount
            "time":"1512721748000",             //Trading time
            "side":2                            //Taker trading side 1-Buy, 2-Sell
        },
        {
            "pair":"LTC_BTC",
            "price":"0.008611",                 //Trading price
            "amount":"24.23584739",             //Trading amount
            "time":"1512721748000",             //Trading time
            "side":2                            //Taker trading side 1-Buy, 2-Sell
        }
    ],
    "cmd":"api/deals"
}
```

### View the market ticker
* GET https://api.bibox.com/v1/mdata?cmd=ticker&pair=BIX_BTC
* POST https://api.bibox.com/v1/mdata

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| pair     | true  | string | Trading pair    |       | BIX_BTC, ETH_BTC, ... |

POST request method: api/ticker

The description of return result
```
{
    "result":{
        "pair":"BIX_BTC",           //Trading pair
        "buy":"0.00582132",         //The highest bid price
        "buy_amount":"1",           //The highest bid amount
        "high":"0.00778847",        //24h The highest price
        "last":"0.00582156",        //The lastest trading price
        "low":"0.00540611",         //24h The lowest price
        "sell":"0.00582152",        //The lowest ask price
        "sell_amount":"1",           //The lowest ask amount
        "timestamp":1510983122665,  //Timestamp
        "vol":"70.50811953"         //24h trading volume
        "percent":"+10.02%"         //24h price change percentage
        "last_cny":"621.53",        //The lastest trading price，equivalent to CNY
        "last_usd":"93.93"          //The lastest trading price，equivalent to USD
    },
    "cmd":"api/ticker"
}
```
Example
```
// Request
{
    "cmd": "api/ticker"
    "body": {
        "pair": "BIX_BTC"
    }
}

// Response
{
    "result":{
        "pair":"BIX_BTC",           //Trading pair
        "buy":"0.00582132",         //The highest bid price
        "buy_amount":"1",           //The highest bid amount
        "high":"0.00778847",        //24h The highest price
        "last":"0.00582156",        //The lastest trading price
        "low":"0.00540611",         //24h The lowest price
        "sell":"0.00582152",        //The lowest ask price
        "sell_amount":"1",           //The lowest ask amount
        "timestamp":1510983122665,  //Timestamp
        "vol":"70.50811953"         //24h trading volume
        "percent":"+10.02%"         //24h price change percentage
        "last_cny":"621.53",        //The lastest trading price，equivalent to CNY
        "last_usd":"93.93"          //The lastest trading price，equivalent to USD
    },
    "cmd":"api/ticker"
}
```
### The trade parameter specification
* GET https://api.bibox.com/v1/orderpending?cmd=tradeLimit

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |

The description of return result
```
{
    "result":{
        "min_trade_price":{             //the minimum price
            "default":"0.00000001",     //the default minimum price, applies to all PAIRs except the PAIRs of USDT-denominated and DAI-denominated
            "USDT":"0.0001",            //the minimum price applies to the PAIRs of USDT-denominated, more than 0.0001 of the decimal part will be automatically discarded
            "DAI":"0.0001"              //the minimum price applies to the PAIRs of DAI-denominated, more than 0.0001 of the decimal part will be automatically discarded
        },
        "min_trade_amount":{            //the minimum amount
            "default":"0.0001"          //the minimum amount applies to all PAIRs, more than 0.0001 of the decimal part will be automatically discarded
        },
        "min_trade_money":{             //the minimum money (money = price * amount)
            "USDT":"1",                 //the minimum money applies to the PAIRs of USDT-denominated
            "DAI":"1",                  //the minimum money applies to the PAIRs of DAI-denominated
            "GUSD":"1",
            "BIX":"3",
            "BTC":"0.0002",
            "ETH":"0.005"
        }
    },
    "cmd":"tradeLimit"
}
```

## Users Asset Information (needs apikey)
### Spot account asset
POST https://api.bibox.com/v1/transfer

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| select     | false  | integer |  View or not the asset details   |       | 0-The total assets of all tokens, 1-the asset details of all tokens |

POST request method: transfer/assets

The description of return result
```
{
    "result":{
        "total_btc":"107.71371658",             //The total assets of all tokens, equivalent to BTC
        "total_cny":"5587362.53",               //The total assets of all tokens, equivalent to CNY
        "total_usd":"4000.30",                  //The total assets of all tokens, equivalent to USD
        "assets_list":[                         //The asset details of tokens
            {
                "coin_symbol":"BTC",
                "balance":"102.31666784",       //Available
                "freeze":"0.01800000",          //Freeze
                "BTCValue":"1100.35043000",     //equivalent to BTC
                "CNYValue":"59448654.69",       //equivalent to CNY
                "USDValue":"8945419.86",        //equivalent to USD
            },
            {
                "coin_symbol":"ETH",
                "balance":"100.00000000",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",
                "CNYValue":"59448654.69",
                "USDValue":"8945419.86", 
            },
            {
                "coin_symbol":"LTC",
                "balance":"125.34853787",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",
                "CNYValue":"59448654.69",  
                "USDValue":"8945419.86", 
            },
            {
                "coin_symbol":"BIX",
                "balance":"712.79411732",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",
                "CNYValue":"59448654.69",
                "USDValue":"8945419.86",
            }
        ]
    },
    "cmd":"transfer/assets"
}
```
Example
```
// Request
{
    "cmd": "transfer/assets"
    "body": {
        "select": 1
    }
}

// Response
{
    "result":{
        "total_btc":"107.71371658",
        "total_cny":"5587362.53",
        "total_usd":"4000.30",
        "assets_list":[
            {
                "coin_symbol":"BTC",
                "balance":"102.31666784",
                "freeze":"0.01800000",
                "BTCValue":"1100.35043000",
                "CNYValue":"59448654.69", 
                "USDValue":"8945419.86",
            },
            {
                "coin_symbol":"ETH",
                "balance":"100.00000000",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",
                "CNYValue":"59448654.69",
                "USDValue":"8945419.86",
            },
            {
                "coin_symbol":"LTC",
                "balance":"125.34853787",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",
                "CNYValue":"59448654.69",
                "USDValue":"8945419.86",
            },
            {
                "coin_symbol":"BIX",
                "balance":"712.79411732",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",
                "CNYValue":"59448654.69", 
                "USDValue":"8945419.86",
            }
        ]
    },
    "cmd":"transfer/assets"
}
```

### Deposit
POST https://api.bibox.com/v1/transfer


Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| coin_symbol     | true  | string |  deposit Token   |       |  BIX, EOS, ...        |


POST request method: transfer/transferIn

The description of return result
```
{
    "result":"xxxxxxxxxxxxxxxxx", // deposit address
    "cmd":"transfer/transferIn"
}
```
Example
```
// Request
{
    "cmd": "transfer/transferIn"
    "body":{
        "coin_symbol":"BIX"
    }
}

// Response
{
    "result":"xxxxxxxxxxxxxxxxx", // deposit address
    "cmd":"transfer/transferIn"
}
```

### Withdraw
POST https://api.bibox.com/v1/transfer


Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| coin_symbol     | true  | string |  withdraw Token   |       |  BIX, ETH, ...        |
| amount     | true  | double |  withdraw amount   |       |          |
| totp_code     | true  | integer |  google code  |       |        |
| trade_pwd     | true  | string |  trade password   |       |        |
| addr     | true  | string |  withdraw address   |       |         |
| addr_remark     | true  | string |  the remark of withdraw address   |       |        |
| memo     | false  | string |  withdraw tag   |       |  memo is required for some tokens, such as EOS    |


POST request method: transfer/transferOut

The description of return result
```
{
    "result":228   //withdrawal id
    "cmd":"transfer/transferOut"
}
```
Example
```
// Request
{
    "cmd": "transfer/transferOut"
    "body":{
        "coin_symbol":"BIX",
        "amount":1,
        "totp_code":703634,
        "trade_pwd":"12345678",
        "addr":"xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
        "addr_remark":"bibox-1",
        "memo":"",
    }
}

// Response
{
    "result":228   // withdrawal id
    "cmd":"transfer/transferOut"
}
```

### Deposit history list
POST https://api.bibox.com/v1/transfer


Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| filter_type     | false  | integer |  filter type   |    0   |   0-all，1-deposit is in process，2-deposit finished，3-deposit failed       |
| coin_symbol     | false  | string |  deposit token   |       |  BIX, ETH, ...        |
| page     | true  | integer |  The page number   |       |  from the page 1    |
| size     | true  | integer |  the amount in one page   |       |  1-50    |

POST request method: transfer/transferInList

The description of return result
```
{
    "result":{
        "count":2,
        "page":1,
        "items":[
            {
                "coin_symbol":"ETH",                        // token
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",  // address
                "amount":"1.00000000",                      // amount
                "confirmCount":"15",                        // the acknowledgment number
                "createdAt":1540641511000,
                "status":2                                 // status,  1-deposit is in process，2-deposit finished，3-deposit failed
            },
            {
                "coin_symbol":"BIX",
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",
                "amount":"1.00000000",
                "confirmCount":"15",
                "createdAt":1540622460000,
                "status":2
            }
        ]
    },
    "cmd":"transfer/transferInList"
}
```
Example
```
// Request
{
    "cmd": "transfer/transferInList"
    "body": {
        "filter_type": 0,
        "page": 1,
        "size": 10,
    }
}

// Response
{
    "result":{
        "count":2,
        "page":1,
        "items":[
            {
                "coin_symbol":"ETH",
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",
                "amount":"1.00000000", 
                "confirmCount":"15", 
                "createdAt":1540641511000,
                "status":2                 
            },
            {
                "coin_symbol":"BIX",
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",
                "amount":"1.00000000",
                "confirmCount":"15",
                "createdAt":1540622460000,
                "status":2
            }
        ]
    },
    "cmd":"transfer/transferInList"
}
```

### Withdraw history list
POST https://api.bibox.com/v1/transfer


Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| filter_type     | false  | integer |  filter type   |       |   -2: The review fails; -1: user canceled; 0: to be reviewed; 1: The review passes (token to be listed); 2: token listing; 3: token listing completed       |
| coin_symbol     | false  | string |  deposit token   |       |  BIX, ETH, ...        |
| page     | true  | integer |  The page number   |       |  from the page 1    |
| size     | true  | integer |  the amount in one page   |       |  1-50    |

POST request method: transfer/transferOutList

The description of return result
```
{
    "result":{
        "count":2,
        "page":1,
        "items":[
            {
                "coin_symbol":"ETH",                        // token
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",  // address
                "amount":"1.00000000",                      // amount
                "fee":"0.00000000",                         // withdraw fee
                "createdAt":1540641511000,
                "memo":"",
                "status":-2                                 // Status, -2: The review fails; -1: user canceled; 0: to be reviewed; 1: The review passes (token to be listed); 2: token listing; 3: token listing completed
            },
            {
                "coin_symbol":"BIX",
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",
                "amount":"1.00000000",
                "fee":"0.00000000",
                "createdAt":1540622460000,
                "memo":"",
                "status":3
            }
        ]
    },
    "cmd":"transfer/transferOutList"
}
```
Example
```
// Request
{
    "cmd": "transfer/transferOutList"
    "body": {
        "page": 1,
        "size": 10,
    }
}

// Response
{
    "result":{
        "count":2,
        "page":1,
        "items":[
            {
                "coin_symbol":"ETH",  
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx", 
                "amount":"1.00000000",
                "fee":"0.00000000",    
                "createdAt":1540641511000,
                "memo":"",
                "status":-2
            },
            {
                "coin_symbol":"BIX",
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",
                "amount":"1.00000000",
                "fee":"0.00000000",
                "createdAt":1540622460000,
                "memo":"",
                "status":3
            }
        ]
    },
    "cmd":"transfer/transferOutList"
}
```

### Query token config
POST https://api.bibox.com/v1/transfer


Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| coin_symbol     | false  | string |  token   |       | BIX, ETH...  |

POST request method: transfer/coinConfig

The description of return result
```
{
    "result":[
      	{
            "coin_symbol":"BTC",
            "original_decimals":8,              //the original decimals of token
            "enable_deposit":1,                 //enable deposit，0-no，1-yes
            "enable_withdraw":1,                //enable withdraw，0-no，1-yes
            "withdraw_fee":0.0005,              //withdraw fee
            "withdraw_min":0.005                //the minimum amount
        },
        {
            "coin_symbol":"BIX",
            "original_decimals":18,
            "enable_deposit":0,
            "enable_withdraw":0,
            "withdraw_fee":2,
            "withdraw_min":10
        },
        ... //other tokens 
    ],
    "cmd":"transfer/coinConfig"
}
```
Example
```
// Request
{
    "cmd": "transfer/coinConfig"
    "body": {
        
    }
}

// Response
{
    "result":[
      	{
            "coin_symbol":"BTC",
            "original_decimals":8, 
            "enable_deposit":1,
            "enable_withdraw":1, 
            "withdraw_fee":0.0005, 
            "withdraw_min":0.005
        },
        {
            "coin_symbol":"BIX",
            "original_decimals":18,
            "enable_deposit":0,
            "enable_withdraw":0,
            "withdraw_fee":2,
            "withdraw_min":10
        },
        ... 
    ],
    "cmd":"transfer/coinConfig"
}
```

### Withdrawal information
POST https://api.bibox.com/v1/transfer


Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| id     | true  | integer |   withdrawal id    |       |   |

POST request method: transfer/withdrawInfo

The description of return result
```
{
    "result":{
      	"id":228,
        "createdAt": 1512756997000,
        "coin_symbol":"LTC",                        //
        "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",  // withdrawal address
        "status":3,                                 // Status, -2: The review fails; -1: user canceled; 0: to be reviewed; 1: The review passes (token to be listed); 2: token listing; 3: token listing completed
        "amount":"1.00000000",                      // amount
        "fee":0.1                                   // fee
    },
    "cmd":"transfer/withdrawInfo"
}
```
Example
```
// Request
{
    "cmd": "transfer/withdrawInfo"
    "body": {
        "id": 228
    }
}

// Response
{
    "result":{
      	"id":228,
        "createdAt": 1512756997000,
        "coin_symbol":"LTC",
        "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",
        "status":3,
        "amount":"1.00000000",
        "fee":0.1
    },
    "cmd":"transfer/withdrawInfo"
}
```


## Transaction(Needs apikey)
### place an order
POST https://api.bibox.com/v1/orderpending


Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| pair     | true  | string |  Trading pair   |       |   BIX_BTC, ETH_BTC, ...       |
| account_type     | true  | integer |  Account type   |       |  0-common account         |
| order_type     | true  | integer |  Trading type   |       |  2-limit order        |
| order_side     | true  | integer |  Trading side   |       |  1-Buy，2-Sell        |
| price     | true  | double |  order price   |       | minimum value 0.00000001         |
| amount     | true  | double |  order amount   |       | minimum value 0.0001         |


POST request method: orderpending/trade

The description of return result
```
{
    "result": 34,     //order id
    "index": 12345,   //user defined random index
    "cmd":"orderpending/trade"
}
```
Example
```
// Request
{
    "cmd": "orderpending/trade",
    "index": 12345,                  //random index, specific one in a batch
    "body": {
        "pair": "BIX_BTC",           
        "account_type": 0, 
        "order_type": 2, 
        "order_side": 1,
        "price": 0.00032, 
        "amount": 1000 
    }
}

// Response
{
    "result": 34,     //order id
    "index": 12345,   //random index, specific one in a batch
    "cmd":"orderpending/trade"
}
```


### cancel an order
POST https://api.bibox.com/v1/orderpending

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| orders_id     | true  | integer |  order id   |       |   |

POST request method: orderpending/cancelTrade

The description of return result
```
{
    "result":"cancelling",
    "index": 12345,   //random index, specific one in a batch
    "cmd":"orderpending/cancelTrade"
}
```
Example
```
// Request
{
    "cmd": "orderpending/cancelTrade",
    "index": 12345,
    "body": {
        "orders_id": 12345
    }
}

// Response
{
    "result":"cancelling",
    "index": 12345,
    "cmd":"orderpending/cancelTrade"
}
```


### The current order list
POST https://api.bibox.com/v1/orderpending

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| pair     | false  | string |  Trading pair   |       |   BIX_BTC, ETH_BTC, ...       |
| account_type     | true  | integer |  Account type   |       |  0-spot account         |
| order_side     | false  | integer |  Trading side   |       |  1-Buy，2-Sell        |
| coin_symbol     | false  | string |  Trading Token   |       |  BIX, EOS, ...        |
| currency_symbol     | false  | string |  Pricing Token   |       |  BTC, USDT, ...        |
| page     | true  | integer |  The page number   |       |  from the page 1    |
| size     | true  | integer |  the amount in one page   |       |  1-50    |


POST request method: orderpending/orderPendingList

The description of return result
```
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":159,
                "createdAt": 1512756997000,
                "account_type":0,  
                "coin_symbol":"LTC",                    //Trading Token
                "currency_symbol":"BTC",                //Pricing Token
                "order_side":2,                         //Trading side 1-Buy, 2-Sell
                "order_type":2,                         //2-limit order
                "price":"0.00900000",                   //order price
                "amount":"1.00000000",                  //order amount
                "money":"0.00900000",                   //currency amount (price * amount)
                "deal_amount":"0.00000000",             //deal amount
                "deal_percent":"0.00%",                 //deal percentage
                "unexecuted":"0.00000000",              //unexecuted amount
                "status":1                              //Status, 1-to be dealt, 2-dealt partly, 3-dealt totally, 4- cancelled partly, 5-cancelled totally, 6-to be cancelled
            }
        ]
    },
    "cmd":"orderpending/orderPendingList"
}
```
Example
```
// Request
{
    "cmd": "orderpending/orderPendingList",
    "body": {
        "account_type": 0,
        "order_side": 2,
        "page": 1,
        "size": 10,
        "coin_symbol": "LTC",
        "currency_symbol": "BTC"
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":159,
                "createdAt": 1512756997000,
                "account_type":0,
                "coin_symbol":"LTC", 
                "currency_symbol":"BTC",
                "order_side":2,
                "order_type":2, 
                "price":"0.00900000",
                "amount":"1.00000000",
                "money":"0.00900000",  
                "deal_amount":"0.00000000",
                "deal_percent":"0.00%",
                "unexecuted":"0.00000000", 
                "status":1 
            }
        ]
    },
    "cmd":"orderpending/orderPendingList"
}
```

### The order history
POST https://api.bibox.com/v1/orderpending

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| pair     | false  | string |  Trading pair   |       |   BIX_BTC, ETH_BTC, ...       |
| account_type     | true  | integer |  Account type   |       |  0-spot account         |
| order_side     | false  | integer |  Trading side   |       |  1-Buy，2-Sell        |
| coin_symbol     | false  | string |  Trading Token   |       |  BIX, EOS, ...        |
| currency_symbol     | false  | string |  Pricing Token   |       |  BTC, USDT, ...        |
| page     | true  | integer |  The page number   |       |  from the page 1    |
| size     | true  | integer |  the amount in one page   |       |  1-50    |
| hide_cancel     | false  | integer |  hide cancelled orders   |       |  0-not hide，1-hide    |


POST request method: orderpending/pendingHistoryList

The description of return result
```
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":159,
                "createdAt": 1512756997000,
                "account_type":0,  
                "coin_symbol":"LTC",                    //Trading Token
                "currency_symbol":"BTC",                //Pricing Token
                "order_side":2,                         //Trading side 1-Buy, 2-Sell
                "order_type":2,                         //2-limit order
                "price":"0.00900000",                   //order price
                "amount":"1.00000000",                  //order amount
                "money":"0.00900000",                   //currency amount (price * amount)
                "deal_amount":"0.00000000",             //deal amount
                "deal_percent":"0.00%",                 //deal percentage
                "unexecuted":"0.00000000",              //unexecuted amount
                "status":3                              //Status, 1-to be dealt, 2-dealt partly, 3-dealt totally, 4- cancelled partly, 5-cancelled totally, 6-to be cancelled
            }
        ]
    },
    "cmd":"orderpending/pendingHistoryList"
}
```
Example
```
// Request
{
    "cmd": "orderpending/pendingHistoryList",
    "body": {
        "account_type": 0,
        "order_side": 2,
        "page": 1,
        "size": 10,
        "coin_symbol": "LTC",
        "currency_symbol": "BTC"
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":159,
                "createdAt": 1512756997000,
                "account_type":0, 
                "coin_symbol":"LTC",
                "currency_symbol":"BTC",
                "order_side":2,
                "order_type":2,
                "price":"0.00900000",
                "amount":"1.00000000",
                "money":"0.00900000",
                "deal_price":"0.00900000",
                "deal_amount":"1.00000000",
                "deal_money":"0.00900000",
                "deal_percent":"100%",
                "status":3
            }
        ]
    },
    "cmd":"orderpending/pendingHistoryList"
}
```


### The order
POST https://api.bibox.com/v1/orderpending

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| id     | true  | integer |  order id   |       |      |
| account_type     | true  | integer |  Account type   |       |  0-spot account         |


POST request method: orderpending/order

The description of return result
```
{
    "result":{
        "id":159,
        "createdAt": 1512756997000,
        "account_type":0,  
        "coin_symbol":"LTC",                    //Trading Token
        "currency_symbol":"BTC",                //Pricing Token
        "order_side":2,                         //Trading side 1-Buy, 2-Sell
        "order_type":2,                         //2-limit order
        "price":"0.00900000",                   //order price
        "amount":"1.00000000",                  //order amount
        "money":"0.00900000",                   //currency amount (price * amount)
        "deal_amount":"0.00000000",             //deal amount
        "deal_percent":"0.00%",                 //deal percentage
        "unexecuted":"0.00000000",              //unexecuted amount
        "status":3                              //Status, 1-to be dealt, 2-dealt partly, 3-dealt totally, 4- cancelled partly, 5-cancelled totally, 6-to be cancelled
    },
    "cmd":"orderpending/order"
}
```
Example
```
// Request
{
    "cmd": "orderpending/order",
    "body": {
        "id": 159
    }
}

// Response
{
    "result":{
        "id":159,
         "createdAt": 1512756997000,
         "account_type":0,
         "pair":"LTC_BTC",
         "coin_symbol":"LTC",
         "currency_symbol":"BTC", 
         "order_side":2,
         "order_type":2,
         "price":"0.00900000",
         "amount":"1.00000000",
         "money":"0.00900000",
         "deal_amount":"0.00000000",
         "deal_percent":"0.00%",
         "unexecuted":"0.00000000",
         "status":1
    },
    "cmd":"orderpending/order"
}
```

### The dealed order history
POST https://api.bibox.com/v1/orderpending

Request parameter

| Name        | Necessary or not | Type   | Description | Default  | Value Range |
| ----------- | ---------------- | ------ | ----------- | --------- | ---------- |
| pair     | false  | string |  Trading pair   |       |   BIX_BTC, ETH_BTC, ...       |
| account_type     | true  | integer |  Account type   |       |  0-spot account         |
| order_side     | false  | integer |  Trading side   |       |  1-Buy，2-Sell        |
| coin_symbol     | false  | string |  Trading Token   |       |  BIX, EOS, ...        |
| currency_symbol     | false  | string |  Pricing Token   |       |  BTC, USDT, ...        |
| page     | true  | integer |  The page number   |       |  from the page 1    |
| size     | true  | integer |  the amount in one page   |       |  1-50    |


POST request method: orderpending/orderHistoryList

The description of return result
```
{
    "result":{
        "count":1,
        "page":1, 
        "items":[ 
            {
                "id":228,
                "createdAt": 1512756997000,
                "account_type":0,
                "coin_symbol":"LTC",
                "currency_symbol":"BTC",
                "order_side":2,
                "order_type":2, 
                "price":"0.00886500", 
                "amount":"1.00000000",
                "money":"0.00886500",
                "fee":0 
            }
        ]
    },
    "cmd":"orderpending/orderHistoryList"
}
```
Example
```
// Request
{
    "cmd": "orderpending/orderHistoryList",
    "body": {
        "account_type": 0,
        "order_side": 2,
        "page": 1,
        "size": 10,
        "coin_symbol": "LTC",
        "currency_symbol": "BTC"
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,
        "items":[ 
            {
                "id":228,
                "createdAt": 1512756997000,
                "account_type":0,
                "coin_symbol":"LTC",
                "currency_symbol":"BTC", 
                "order_side":2, 
                "order_type":2,
                "price":"0.00886500", 
                "amount":"1.00000000",
                "money":"0.00886500",
                "fee":0
            }
        ]
    },
    "cmd":"orderpending/orderHistoryList"
}
```