    <h4 id="con_2">Candlestick API</h4>
    <h5>Data File:</h5>
    <p>
        [BTC] http://api.huobi.com/staticmarket/ticker_btc_json.js <br>
        [LTC] http://api.huobi.com/staticmarket/ticker_ltc_json.js
    </p>
    <h5>Data Format:</h5>
    {"ticker":{"high":86.48,"low":79.75,"last":83.9,"vol":2239560.1752883,"buy":83.88,"sell":83.9}}

    <h4 id="con_0">深度数据接口（json格式）</h4>
    <h5>数据文件</h5>
    <p>
        [BTC] http://api.huobi.com/staticmarket/depth_btc_json.js <br>
        [LTC] http://api.huobi.com/staticmarket/depth_ltc_json.js <br>
    </p>
    <p>
        指定深度数据条数（1-150条） <br>
        [BTC] http://api.huobi.com/staticmarket/depth_btc_X.js <br>
        [LTC] http://api.huobi.com/staticmarket/depth_ltc_X.js <br>
        X表示返回多少条深度数据，可取值 1-150
    </p>
    <h5>数据格式</h5>
    {"asks":[[90.8,0.5],...],"bids":[[86.06,79.243],...]]<br>
    卖:价格:累积量,...    买:价格:累积量...

    <h4 id="con_1">Interval</h4>
<h5>Data File:</h5>
<p>
    [BTC] http://api.huobi.com/staticmarket/btc_kline_[period]_json.js <br>
    [LTC] http://api.huobi.com/staticmarket/ltc_kline_[period]_json.js
</p>
<table class="table table-bordered">
    <thead>
    <tr>
        <th>period Parameter</th>
        <th>Instructions </th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>001</th>
        <td>1Minu</td>
    </tr>
    <tr>
        <th>005</th>
        <td>5Minu</td>
    </tr>
    <tr>
        <th>015</th>
        <td>15Minu</td>
    </tr>
    <tr>
        <th>030</th>
        <td>30Minu</td>
    </tr>
    <tr>
        <th>060</th>
        <td>60Minu</td>
    </tr>
    <tr>
        <th>100</th>
        <td>Day</td>
    </tr>
    <tr>
        <th>200</th>
        <td>Week</td>
    </tr>
    <tr>
        <th>300</th>
        <td>Month</td>
    </tr>
    <tr>
        <th>400</th>
        <td>Year</td>
    </tr>
    <tr>
    	<th>Example</th>
        <td>
            [BTC] http://api.huobi.com/staticmarket/btc_kline_005_json.js <br>
            [LTC] http://api.huobi.com/staticmarket/ltc_kline_005_json.js
        </td>
    </tr>
    </tbody>
</table>
<h5>Data Format:（json）</h5>
<p>
    [["20140417095000000",3297,3305,3290,3303,386.3926],...]<br>
    日期时间，开盘价，最高价，最低价，收盘价，成交量
</p>
<p></p>
<p><b>Cases:</b></p>
<p><img src="http://dev.static.huobi.com/img/help/market_help_img1.png"></p>


<h4 id="con_3">Order Book &amp; TAS</h4>
<h5>Data File:</h5>
<p>
    [BTC] http://api.huobi.com/staticmarket/detail_btc_json.js<br>
    [LTC] http://api.huobi.com/staticmarket/detail_ltc_json.js
</p>
<h5>Data Format:(json)：</h5>
<p>
amount: 63165 //Volume <br>
level: 86.999 //Percent Change<br>
buys: Array[10] //Bid 10 <br>
p_high: 4410 //High <br>
p_last: 4275 &nbsp;//Close<br>
p_low: 4250 //Low<br>
p_new: 4362 //Latest<br>
p_open: 4275 //Open<br>
sells: Array[10] //Ask 10<br>
top_buy: Array[5] //Bid 5<br>
top_sell: Object //Ask 5 <br>
total: 273542407.24361 //Total(RMB) <br>
trades: Array[15] //Real Time Transations</p>
<p><b>Order Book Cases:</b></p>
<p><img src="http://dev.static.huobi.com/img/help/market_help_img3.png"></p>
<p><b>Actual Filled Cases:</b></p>
<p><img src="http://dev.static.huobi.com/img/help/market_help_img4.png"></p>
