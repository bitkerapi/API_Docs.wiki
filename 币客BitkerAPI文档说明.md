REST_API_Reference
symbol 规则： 基础币种+计价币种。如BTC/USDT，symbol为btc_usdt；ETH/BTC， symbol为eth_btc。以此类推

行情API
在调用行情接口时，请添加get参数，key为apikey，value为网页上申请的apikey值。
例：
https://api.bitker.com/market/depth?symbol=eth_btc&type=0&apikey=5af48c33-d593-468b-aec3-cd871c222180
