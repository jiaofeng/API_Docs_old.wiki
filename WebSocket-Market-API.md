<h4 id="con_1">1.	General</h4>
<h5>1.1	For What</h5>
<p>
	This document specifies Market API of Huobi trading platform. Those who wish easily to achieve full real-time data from Huobi.com can implement this interface and quickly acquire the relevant skills. Furthermore, it is also a handbook for developers to check Huobi API parameters more conveniently.
</p>

<h5>1.2	For Whom</h5>
<p>
	We write this document for those who take position of Product Manager, Technical Director, Project Manager, Architect, Developer, Test Engineer, Design Reviews, User Manual's Writer and etc.
</p>

<h5>1.3	Other information</h5>
<p>
	Huobi market-API currently uses Socket.IO protocol, which is compatible with websocket, flashsocket, xhr-polling, jsonp-polling and etc. Web, webapp(html5) or native client can easily access into Huobi.com to achieve real-time data regardless of using computer or mobile device.
</p>
<p>
	The current version of Socket.IO is 0.9.16, which is acknowledged as the most stable(bug-free) one by majorities. 0.9.16 version of socket.io-client is designed for js users, for other assembly language users, please find in open-source library on gibhub.
</p>

<h4 id="con_2">2.	Market API introduction</h4>
<h5>2.1	Type of APIs</h5>
<p>
	There are 3 types of API: <br>
	1. Service API<br>
	2. Market data API<br>
	3. History data API<br>
	The details of these APIs are as follows:<br>
</p>
<b>1)	Service API:</b>
<p>
	reqSymbolList: Request symbol list.<br>
	reqSymbolDetail: Request symbol details.<br>
	reqMsgSubscribe: Push message to subscribe.<br>
	reqMsgUnsubscribe: Push message to cancel subscription.
</p>
<b>2)	Market data API:</b>
<p>
	marketDetail: Push market detail.<br>
	tradeDetail: Push trade details.<br>
	marketDepthTop: Push top 150 market-depth data.<br>
	marketDepthTopShort: Push top short 20 market-depth data.<br>
	marketDepth: Push market-depth data.<br>
	marketDepthTopDiff: Push top market-depth difference.<br>
	marketDepthDiff: Push market-depth difference.<br>
	lastKLine: Push the last data details from candlestick chart.<br>
	lastTimeLine: Push the last time-interval data.<br>
	marketOverview: Push the market overview data.<br>
	marketStatic: Push market statistics details.(Temporarily not supported)
</p>

<b>3)	History data API:</b>
<p>
	reqTimeLine: Request history time-interval.<br>
	reqKLine: Request history candlestick data.<br>
	reqMarketDepthTop: Request top market-depth.<br>
	reqMarketDepth: Request market-depth.<br>
	reqTradeDetailTop: Request top trade details.<br>
	reqMarketDetail: Request market details.
</p>

<h5>2.2 Definition of API constant</h5>
<p>
	Detailed definitions of each API are included in the article常量、JSON字段定义(Field definitions of constants and JSON) of 火币行情服务器-开放接口设计.xlsx(API design of Huobi market data  server.xlsx), here is download address of design document:<br>
	<a href="https://news.huobi.com/download/socket_doc.zip">Download</a>
</p>

<h5>2.3 Market-API demo</h5>
<p>
	Node.js demo find in node: huobi-hq-push-demo.js<br>
	Steps:<br>
	1. Install node and socket.io-client:npm install socket.io-client@0.9.16.<br>
	2. Download huobi-hq-push-demo.js:<br>
	<a href="https://news.huobi.com/download/socket_demo_js.zip">Download</a><br>
	3. Execute node huobi-hq-push-demo.js.

</p>

<h4 id="con_3">3.Data formats</h4>
<h5>3.1	Request address</h5>
<p>Market data server address: hq.huobi.com:80</p>

<h5>3.2	Market-API introduction</h5>
<b>1)	Get symbol list</b>
<p>
	reqSymbolList-- Get symbol list and basic information. Each message contains one or many symbol details (integration, string, json object, json array).
</p>
<p>
	Client requests additions from market data server listed as follows:
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Get symbol list</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqSymbolList</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Optional</td>
			<td>[btccny,ltccny]</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.
Symbol list(integration, string, json object, json array). Return all symbol if no code exists.</td>
		</tr>
	</tbody>
</table>

<p>Market data server returns additions to the client listed as follows:</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get symbol list</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqSymbolList</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>成功(Success)</td>
			<td>Return tips</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Data body</td>
		</tr>
	</tbody>
</table>

<b>2)	Get detailed info of symbol list</b>
<p>
	reqSymbolDetail--Fetch detailed info of symbol list. Each info includes one or many symbol list details(integration, string, json object, json array).
</p>
<p>
	Client requests additions from market data server listed as follows:
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Get symbol details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqSymbolDetail</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Required</td>
			<td>[btccny,ltccny]</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
	</tbody>
</table>
<p>Market data server returns additions to the client listed as follows:</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get symbol details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqSymbolDetail</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>成功(Success)</td>
			<td>Return tips</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Data body</td>
		</tr>
	</tbody>
</table>

<b>3)	Push subscription message</b>
<p>
	reqMsgSubscribe-- Push subscription message that contains symbol and  message type. User can subscribe many times but subject to final confirmation.
</p>
<p>
	Client requests additions from market data server listed as follows:
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Push subscription request</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMsgSubscribe</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Required</td>
			<td>{Name:[{"symbolId":Array,"pushType":Array,"period":Candlestick period array,"percent":Array of market depth Percentage }]}</td>
			<td>A symbol list that needs to push. Each request includes symbol, message type, and push strategy</td>
		</tr>
	</tbody>
</table>
<p>Market data server returns additions to client listed as follows:</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Push subscription request</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMsgSubscribe</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>成功(Success)</td>
			<td>Return tips</td>
		</tr>
	</tbody>
</table>

<b>4)	Push message of subscription cancelation</b>
<p>
	reqMsgUnsubscribe--Push message of subscription cancelation, in which contains symbol and message type. User can subscribe many times but cancel it only for once. Short-valid message will not demonstrate due to the last request covers the previous one.
</p>
<p>
	Client requests additions from market data server listed as follows:
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Push message of subscription cancelation</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMsgUnsubscribe</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Required</td>
			<td>{Name:[{"symbolId":Array,"pushType":Array,"period":Candlestick period array,"percent":Array of market depth Percentage }]}</td>
			<td>A symbol list needs to push. Each request includes symbol, message type and  push strategy</td>
		</tr>
	</tbody>
</table>
<p>Market data server returns additions to the client listed as follows:</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Push cancelation request</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMsgUnsubscribe</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>成功(Success)</td>
			<td>Return tips</td>
		</tr>
	</tbody>
</table>

<b>5)	Get history time-interval data</b>
<p>
	reqTimeLine-- Get history time-interval data, default 300 items.
</p>
<p>
	Client requests additions from market data server listed as follows:
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get history time-interval data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTimeLine</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
		<tr>
			<th>from</th>
			<td>Optional</td>
			<td></td>
			<td>Begin time, default time- interval 300 items.</td>
		</tr>
		<tr>
			<th>to</th>
			<td>Optional</td>
			<td></td>
			<td>End time, default to latest.</td>
		</tr>
	</tbody>
</table>
<p>Market data server returns additions to the client listed as follows:</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get history time-interval data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTimeLine</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>成功(Success)</td>
			<td>Return tips</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Data body</td>
		</tr>
	</tbody>
</table>

<b>6)	Get history candlestick details</b>
<p>
	reqKLine--Get history candlestick info, default 300 items.
</p>
<p>
	Client requests additions from market data server listed as follows:
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">Get history candlestick data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqKLine</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
		<tr>
			<th>period</th>
			<td>Required</td>
			<td></td>
			<td>Type of candlestick chart</td>
		</tr>
		<tr>
			<th>from</th>
			<td>Optional</td>
			<td></td>
			<td>Begin time, default time interval of 300 items.</td>
		</tr>
		<tr>
			<th>to</th>
			<td>Optional</td>
			<td></td>
			<td>End time, default to latest</td>
		</tr>
	</tbody>
</table>
<p>Market data server returns additions to the client listed as follows:</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">Get history candlestick data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTimeLine</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>成功(Success)</td>
			<td>Return tips</td>
		</tr>
		<tr>
			<th>period</th>
			<td>Required</td>
			<td></td>
			<td>Type of candlestick chart</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Data body</td>
		</tr>
	</tbody>
</table>

<b>7)	Get top market-depth</b>
<p>
	reqMarketDepthTop--Get full Top market-depth.
</p>
<p>
	Client requests additions from market data server listed as follows:
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Get top market-depth data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDepthTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
	</tbody>
</table>
<p>Market data server returns additions to the client listed as follows:</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">Get top market-depth data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDepthTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>成功(Success)</td>
			<td>Return tips</td>
		</tr>
		<tr>
			<th>version</th>
			<td>Optional</td>
			<td></td>
			<td>Market data snapshot(Removed)</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Data body</td>
		</tr>
	</tbody>
</table>

<b>8)	Get market-depth</b>
<p>
	reqMarketDepth--Get full market-depth.
</p>
<p>
	Client requests additions from market data server listed as follows:
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Get market-depth data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDepthTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
		<tr>
			<th>percent</th>
			<td>Required</td>
			<td></td>
			<td>Percentage of market depth, 10% default</td>
		</tr>
	</tbody>
</table>
<p>Market data server returns additions to the client listed as follows:</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get market-depth data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDepthTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>version</th>
			<td>Optional</td>
			<td></td>
			<td>Market-depth snapshot (Removed)</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Data body</td>
		</tr>
	</tbody>
</table>

<b>9)	Get top trade details</b>
<p>
	reqMarketDetail --Get full market-depth.
</p>
<p>
	Client requests additions from market data server listed as follows:
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Get top trade details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTradeDetailTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
		<tr>
			<th>Count</th>
			<td>Optional</td>
			<td></td>
			<td>Get exact number of detailed information, 50 defaults</td>
		</tr>
	</tbody>
</table>
<p>Market data server returns additions to the client listed as follows:</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get top trade  details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTradeDetailTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td></td>
			<td>Return tips</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Data body</td>
		</tr>
	</tbody>
</table>

<b>10)	Get market details</b>
<p>
	reqMarketDetail--Get market details.
</p>
<p>
	Client requests additions from market data server listed as follows:
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Get market details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDetail</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
	</tbody>
</table>
<p>Market data server returns additions to the client list as follows:</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field</th>
			<th style="width: 60px;">Tick</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get market details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTradeDetailTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td></td>
			<td>Return tips</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Data body</td>
		</tr>
	</tbody>
</table>
<h5 id="con_4">API instances</h5>
<b>API design of Huobi market data  server</b>
<p><a href="https://news.huobi.com/download/socket_doc.zip">Download</a></p>
<b>Node.js demo</b>
<p><a href="https://news.huobi.com/download/socket_demo_js.zip">Download</a></p>
