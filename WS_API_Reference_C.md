
**Table of Contents**

- [WebSocket API Reference](#websocket-api-reference)
- [Subscribe Kline data bibox_sub_spot_$pair_kline_$period](#subscribe-kline-data-bibox_sub_spot_pair_kline_period)
- [Subscribe Market data bibox_sub_spot_ALL_ALL_market](#subscribe-market-data-bibox_sub_spot_all_all_market)
- [Subscribe Depth data bibox_sub_spot_$pair_depth](#subscribe-depth-data-bibox_sub_spot_pair_depth)
- [Subscribe Deals data bibox_sub_spot_$pair_deals](#subscribe-deals-data-bibox_sub_spot_pair_deals)
- [Subscribe Ticker data bibox_sub_spot_$pair_ticker](#subscribe-ticker-data-bibox_sub_spot_pair_ticker)
- [Subscribe Login date bibox_sub_spot_ALL_ALL_login](#subscribe-login-date-bibox_sub_spot_all_all_login)
- [Subscribe indexMarket bibox_sub_spot_ALL_ALL_indexMarket](#subscribe-indexmarket-bibox_sub_spot_all_all_indexmarket)
- [Subscribe the price limit of taking contract orders bibox_sub_spot_ALL_ALL_contractPriceLimit](#subscribe-the-price-limit-of-taking-contract-orders-bibox_sub_spot_all_all_contractpricelimit)


## WebSocket API Reference

## Subscribe Kline data bibox_sub_spot_$pair_kline_$period

Refer to [spot goods API Reference](https://github.com/Biboxcom/API_Docs_en/wiki/WS_API_Reference)
> pair parameter of contract: BTCUSDT perpetual contract = 4BTC_USDT, ETHUSDT perpetual contract = 4ETH_USDT, by parity of reasoning

data description
```
  "data": {
    "time": the starting time of a cycle of the k-line,
    "count": transanction completed,
    "open": opening price,
    "high": the highest price,
    "low": the lowest price,
    "close": closing price
    "vol": trading volume (Cont)
  }

```

## Subscribe Market data bibox_sub_spot_ALL_ALL_market 

Refer to [spot goods API Reference](https://github.com/Biboxcom/API_Docs_en/wiki/WS_API_Reference)

data description
```
 {
     "id": trading pair id
     "coin_symbol": trading token, for example: 4BTC, 4ETH
     "currency_symbol": pricing token
     "last": the latest price in 24h
     "high": the highest price in 24h
     "low": the lowest price in 24h
     "change": change in 24h
     "percent": change percent in 24h
     "vol24H": trading volume in 24h (Cont)
     "amount": trading amount in 24h (USDT)
     "last_cny": the latest price in CNY
     "high_cny": the highest price in CNY
     "low_cny": the lowest price in CNY
     "last_usd": the latest price in USD
     "high_usd": the highest price in USD
     "low_usd": the lowest price in USD
 }
```

## Subscribe Depth data bibox_sub_spot_$pair_depth

Refer to [spot goods API Reference](https://github.com/Biboxcom/API_Docs_en/wiki/WS_API_Reference)
>  pair parameter of contract: BTCUSDT perpetual contract = 4BTC_USDT, ETHUSDT perpetual contract = 4ETH_USDT, by parity of reasoning


data description
```
"bids": buyer's depth list
"asks": seller's depth list
{
    "price": limit order price
    "volume": limit order size (Cont)
}
```

## Subscribe Deals data bibox_sub_spot_$pair_deals

Refer to [spot goods API Reference](https://github.com/Biboxcom/API_Docs_en/wiki/WS_API_Reference)
>  pair parameter of contract: BTCUSDT perpetual contract = 4BTC_USDT, ETHUSDT perpetual contract = 4ETH_USDT, by parity of reasoning

data description
```
{
    "id": transanction history id
    "pair": trading pair, 4BTC_USDT、4ETH_USDT...
    "price": average transaction price
    "amount": deal amount,
    "time": transaction time
    "side": transaction side, 1-open long, 2-open short
}
```

## Subscribe Ticker data bibox_sub_spot_$pair_ticker

Refer to [spot goods API Reference](https://github.com/Biboxcom/API_Docs_en/wiki/WS_API_Reference)
>  pair parameter of contract: BTCUSDT perpetual contract = 4BTC_USDT, ETHUSDT perpetual contract = 4ETH_USDT, by parity of reasoning

data description
```
"data":{
   "pair": trading pair
   "last": the latest transaction price
   "last_cny": the latest transaction price in CNY
   "last_usd": the latest transaction price in USD
   "high": the highest price in 24h
   "low": the lowest price in 24h
   "buy": the latest buy-1 price
   "buy_amount": buy-1 amount (Cont)
   "sell": the latest sell-1 price
   "sell_amount": sell-1 amount (Cont)
   "vol": transaction amount in 24h (Cont)
   "percent": change percent in 24h
   "timestamp": timestamp
   "base_last_cny": the latest transaction price in CNY (remaining 8 decimal places)
}
```

## Subscribe Login date bibox_sub_spot_ALL_ALL_login

Refer to [spot goods API Reference](https://github.com/Biboxcom/API_Docs_en/wiki/WS_API_Reference)
>  pair parameter of contract: BTCUSDT perpetual contract = 4BTC_USDT, ETHUSDT perpetual contract = 4ETH_USDT, by parity of reasoning

The example of dealing returning data
contract_assets
```
[
    {
        "channel":"bibox_sub_spot_ALL_ALL_login",
        "binary":"0",
        "data_type":1,
        "data":{
            "contract_assets":{
                "user_id":10101010,
                "coin_symbol":"USDT",
                "balance":"99.1823", // available balance
                "freeze":"0.7899", // frozen amount
                "profit":"-3.6816",
                "margin":"0.7899", // frozen margin 
                "imargin":"0.0000" // frozen limit order amount
            }
        }
    }
]
```

contract position contract_order
```
[
    {
        "channel":"bibox_sub_spot_ALL_ALL_login",
        "binary":"0",
        "data_type":1,
        "data":{
            "contract_order":{
                "user_id":10101010,
                "coin_symbol":"USDT",
                "pair":"4BTC_USDT", // contract symbol
                "order_side":2, // position side, 1long, 2short
                "price":"3949.7850", // average open position price
                "price_up":"4009.0200", // average limit order price in long position
                "price_down":"3946.0300", // average limit order price in short position
                "fee_rate":"0.0000",
                "contract":2, // position size (Cont)
                "margin":"1.5799", // margin
                "imargin":"0.0000", // limit order amount
                "icontract_up":1, // uncompleted Cont of limit order in long position
                "icontract_down":0, // uncompleted Cont of limit order in short position 
                "leverage":"50", // leverage, o represents Cross margin
                "price_force":"4009.0318", // forced liquidation price
                "price_alert":"3989.2829", // forced liquidation alart price 
                "profit":"-3.5492" 
            }
        }
    }
]
```

limit order contract_pending
```
[
    {
        "channel":"bibox_sub_spot_ALL_ALL_login",
        "binary":"0",
        "data_type":1,
        "data":{
            "contract_pending":{
                "id":"628754", // order number
                "user_id":10101010,
                "coin_symbol":"USDT",
                "pair":"4BTC_USDT", // contract symbol
                "order_side":1, // 1long, 2short
                "order_type":1,
                "price":"4009.0200", // order price
                "contract":1, // order size
                "fee_rate_maker":"0.0000",
                "fee_rate_taker":"0.0000",
                "order_from":1,
                "status":3, // 0，1:Uncompleted  2. Partly completed 3. Above: Completed
                "price_deal":"3952.5600", // average transaction price
                "contract_deal":1, // completed Cont
                "deal_count":1,
                "createdAt":1550671734000, // order time
                "updatedAt":1550671734000
            }
        }
    }
]
```

transaction records contract_detail
```
[
    {
        "channel":"bibox_sub_spot_ALL_ALL_login",
        "binary":"0",
        "data_type":1,
        "data":{
            "contract_detail":{
                "order_id":"628754", // order id
                "user_id":10101010,
                "coin_symbol":"USDT",
                "pair":"4BTC_USDT", // contract symbol
                "order_side":1, // 1long, 2short
                "order_type":1, // 1market price, 2limit price
                "order_from":1,
                "contract":1, // deal number 
                "price":"4009.0200", // open position price 
                "price_deal":"3952.5600", // transaction price
                "fee":"0.0000", // transaction fee
                "is_maker":0, // maker or not
                "is_cancel":0, // canceled order or not
                "is_persist":0,
                "force_sub":0,
                "createdAt":1550671735000, // generation time
                "updatedAt":1550671735000
            }
        }
    }
]
```

position change records contract_deal_log
```
{
    "channel":"bibox_sub_spot_ALL_ALL_login",
    "binary":"0",
    "data_type":1,
    "data":{
        "contract_deal_log":{
            "id":"1125899906842966183", 
            "user_id":10040000,
            "type":"1", // 1 open orders，2 close orders，3 liquidation，4 ADL
            "pair":"4ETH_USDT",
            "coin_symbol":"USDT",
            "price_open":"182.2091272149", // position open price
            "price":"181.1900", // order open price
            "price_deal":"181.1900", // order deal price
            "contract":"1", // deal amount, maybe < 0
            "profit":"0", // profit
            "fee":"0.0011", // fee
            "order_side":1, // 1long, 2short
            "createdAt":1572855008209,
            "updatedAt":1572855008209
        }
    }
}
```

## Subscribe indexMarket bibox_sub_spot_ALL_ALL_indexMarket

After buliding the connection with WebSocket API, sending the data with the following format to server to subscribe data 
```
{
    "event":"addChannel",
    "channel":"bibox_sub_spot_ALL_ALL_indexMarket",
    "binary":1
}
```

Dealt correctly
```
{
    "event":"addChannel",
    "channel":"bibox_sub_spot_ALL_ALL_indexMarket",
    "binary":1
}
```

The example of dealing returning data successfully 
```
[
    {
        "id":147,
        "is_hide":0,
        "pair_type":0,
        "area_id":15,
        "coin_symbol":"ETH",
        "currency_symbol":"USDT",
        "last":"147.1849",
        "high":"148.3986",
        "low":"140.4113",
        "change":"-0.5364",
        "percent":"-0.36%",
        "vol24H":"43108",
        "amount":"6240970.83",
        "last_cny":"989.4382",
        "base_last_cny":"",
        "high_cny":"997.5971",
        "low_cny":"943.9036",
        "last_usd":"147.1848",
        "high_usd":"148.3985",
        "low_usd":"140.4113"
    },
    {
        "id":146,
        "is_hide":0,
        "pair_type":0,
        "area_id":15,
        "coin_symbol":"BTC",
        "currency_symbol":"USDT",
        "last":"3955.1652",
        "high":"3993.1069",
        "low":"3880.6072",
        "change":"+6.1701",
        "percent":"+0.16%",
        "vol24H":"43109",
        "amount":"169654088.16",
        "last_cny":"26588.2733",
        "base_last_cny":"",
        "high_cny":"26843.3333",
        "low_cny":"26087.0635",
        "last_usd":"3955.1651",
        "high_usd":"3993.1068",
        "low_usd":"3880.6072"
    }
]
```

data  description description
```
 {
     "id":147,
     "is_hide":0,
     "pair_type":0,
     "area_id":15,
     "coin_symbol":"ETH", // token symbol
     "currency_symbol":"USDT", // currency of price，USDTFUND stands for premium index
     "last":"147.1867", // the latest price
     "high":"148.3986",
     "low":"140.4113",
     "change":"-0.5346",
     "percent":"-0.36%",
     "vol24H":"43109",
     "amount":"6241118.04",
     "last_cny":"989.4508",
     "base_last_cny":"",
     "high_cny":"997.5971",
     "low_cny":"943.9036",
     "last_usd":"147.1867",
     "high_usd":"148.3985",
     "low_usd":"140.4113"
 }
```

Client will receive data as long as the index updated, for example
```
{
    "id":147,
    "is_hide":0,
    "pair_type":0,
    "area_id":15,
    "coin_symbol":"ETH",
    "currency_symbol":"USDT",
    "last":"147.1867",
    "high":"148.3986",
    "low":"140.4113",
    "change":"-0.5346",
    "percent":"-0.36%",
    "vol24H":"43109",
    "amount":"6241118.04",
    "last_cny":"989.4508",
    "base_last_cny":"",
    "high_cny":"997.5971",
    "low_cny":"943.9036",
    "last_usd":"147.1867",
    "high_usd":"148.3985",
    "low_usd":"140.4113"
}
```

## Subscribe the price limit of taking contract orders bibox_sub_spot_ALL_ALL_contractPriceLimit

After buliding the connection with WebSocket API, sending the data with the following format to server to subscribe data 
```
{
    "event":"addChannel",
    "channel":"bibox_sub_spot_ALL_ALL_contractPriceLimit",
    "binary":1
}
```

Dealt correctly
```
{
    "event":"addChannel",
    "channel":"bibox_sub_spot_ALL_ALL_contractPriceLimit",
    "binary":1
}
```

The example of dealing returning data successfully 
```
{
    "4BTC_USDT":{
        "min_up":"2964.4562",
        "max_up":"4090.9496",
        "min_down":"3814.2670",
        "max_down":"4940.7603",
        "market_up":"4090.9496",
        "market_down":"3814.2670"
    },
    "4ETH_USDT":{
        "min_up":"110.3038",
        "max_up":"155.1606",
        "min_down":"138.9828",
        "max_down":"183.8396",
        "market_up":"155.1606",
        "market_down":"138.9828"
    }
}
```

data  description
```{
       "4BTC_USDT":{ // contract symbol 
           "min_up":"2964.4562", // minimum price of opening long
           "max_up":"4090.9496", // maximum price of opening long
           "min_down":"3814.2670", // minimum price of opening short
           "max_down":"4940.7603", // maximum price of opening short
           "market_up":"4090.9496", // maximum price of opening long at the market price
           "market_down":"3814.2670" // minimum price of opening short at the market price
       }
   }
 
```

Client will receive data as long as the limit of order price updated, for example
```
{
    "4BTC_USDT":{
        "min_up":"2964.4562",
        "max_up":"4090.9496",
        "min_down":"3814.2670",
        "max_down":"4940.7603",
        "market_up":"4090.9496",
        "market_down":"3814.2670"
    },
    "4ETH_USDT":{
        "min_up":"110.3038",
        "max_up":"155.1606",
        "min_down":"138.9828",
        "max_down":"183.8396",
        "market_up":"155.1606",
        "market_down":"138.9828"
    }
}
```
