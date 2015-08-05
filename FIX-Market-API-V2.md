<div class="api_content">
<h5 id="con_0">Brief on FIX Protocol</h5>
<p>
	The Financial Information eXchange("FIX") Protocol is a series of messaging specifications for the electronic
	communication of financial data, including trade-related messages. It is a globally accepted standard of messaging
	specifications developed through the collaboration of banks, brokers, exchanges , institutional investors, and
	information technology providers from around the world. It provides SSL-encrypted data stream and ensures
	reliable&amp;swift transmission mechanism for all users. The current version of Huobi FIX Protocol is V4.4.
</p>
<h5>Data format of FIX Protocol</h5>
<p>Huobi uses the standard header and trailer structure for all messages:</p>
<p>Header + Body + trailer</p>
<p>Each message is marked by <tag>= <value> and separated by "&lt;&gt;". Excluded some of the special specifications, all messages are sorted by random order and ended with "|". </value></tag></p>
<p>8=FIX.4.4|9=144|35=V|34=2|49=234abcxyzc|52=20140411-13:49:41.295|56=EXCHANGE|262=md1397224181279| 263=1|264=100|146=1|55=BTC/CNY|267=6|269=4|269=5|269=7|269=8|269=9|269=B|10=249|</p>

<h4>Fix details</h4>
<h5 id="con_1">1.Session</h5>
<b>1.1 Logon(A)</b>
<p>
	Logon(A) is the first message sent by client after session successfully established between server and client.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Logon(A)</th>
			<th>HeartBtInt</th>
			<td>Y</td>
			<td>Used to declare the timeout interval in seconds for generation heartbeats. The value should be agreed upon
				by both sides and specified by the logon initiator and echoed back by the logon acceptor.
			</td>
		</tr>
		<tr>
			<th>ResetSeqNumFlag</th>
			<td>N</td>
			<td>Indicates whether both sides should reset sequence numbers.</td>
		</tr>
		<tr>
			<th>Username</th>
			<td>Y</td>
			<td>AccessKey(Application needed)</td>
		</tr>
		<tr>
			<th>Password</th>
			<td>Y</td>
			<td>SecretKey(Application needed)</td>
		</tr>
	</tbody>
</table>
<b>1.2 Logout(5)</b>
<p>
	If server side authenticates the request from client is illegal, a LOGOUT message will be sent to request the client
	to terminate the session. Closing connections in any other way is considered abnormal behavior.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="2">Logout(5)</th>
			<th>Text</th>
			<td>N</td>
			<td>Free format text string specifying the logout reason</td>
		</tr>
		<tr>
			<th>LogoutReason</th>
			<td>N</td>
			<td>Indicates logout reason</td>
		</tr>
	</tbody>
</table>
<b>1.3 HeartBeat(0)</b>
<p>
	When either end of a FIX connection has not sent or received any data for [HeartBtInt] seconds, it will transmit a
	Heartbeat(0) message. When either end of a FIX connection has not received any data for [HeartBtInt] seconds, it
	will transmit a Test Request Message(1). If there is still no response, the session will be considered lost and
	corrective action will be initiated.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="1">HeartBeat(0)</th>
			<th>TextReqID</th>
			<td>N</td>
			<td>HeartBeat request ID</td>
		</tr>
	</tbody>
</table>
<b>1.4 ResendRequest(2)</b>
<p>
	This function is utilized if a sequence number gap is detected, if the receiving application lost a message, or as a
	function of the initialization process.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="1">ResendRequest(2)</th>
			<th>TextReqID</th>
			<td>N</td>
			<td>ResendRequest ID</td>
		</tr>
	</tbody>
</table>

<h5 id="con_2">2. Trading Interface</h5>
<b>2.1 AccountInfoRequest(Z1000)</b>
<p>
	Huobi uses AccountInfoRequest(Z1000) to send request account information after logon succeeds.
	AccountInfoRequest(Z1000) is customized message type, which is specified by Huobi and can be extended by developers.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="8">AccountInfoRequest(Z1000)</th>
			<th>Account</th>
			<td>Y</td>
			<td>AccessKey</td>
		</tr>
		<tr>
			<th>AccReqID</th>
			<td>Y</td>
			<td>Request ID</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>BTC/LTC</td>
		</tr>

	</tbody>
</table>
<b>2.2 AccountInfoResponse(Z1001)</b>
<p>
	Fix server receives the request through AccountInfoRequest(Z1000) and then echoes the account information back to
	the client through AccountInfoReponse(Z1001).
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="8">AccountInfoResponse(Z1001)</th>
			<th>Account</th>
			<td>Y</td>
			<td>AccessKey</td>
		</tr>
		<tr>
			<th>AccReqID</th>
			<td>N</td>
			<td>Request ID and account info</td>
		</tr>
		<tr>
			<th>Free_CNY</th>
			<td>N</td>
			<td>Available CNY</td>
		</tr>
		<tr>
			<th>Free_BTC</th>
			<td>N</td>
			<td>Available BTC</td>
		</tr>
		<tr>
			<th>Free_LTC</th>
			<td>N</td>
			<td>Available LTC</td>
		</tr>
		<tr>
			<th>Freezed_CNY</th>
			<td>N</td>
			<td>Frozen CNY</td>
		</tr>
		<tr>
			<th>Freezed_BTC</th>
			<td>N</td>
			<td>Frozen BTC</td>
		</tr>
		<tr>
			<th>Freezed_LTC</th>
			<td>N</td>
			<td>Frozen LTC</td>
		</tr>
	</tbody>
</table>

<b>2.3 NewOrderSingle(D)</b>
<p>
	Create new order through NewOrderSingle(D) when Logon succeeds.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="10">NewOrderSingle(D)</th>
			<th>Account</th>
			<td>Y</td>
			<td>AccessKey</td>
		</tr>
		<tr>
			<th>ClOrdID</th>
			<td>Y</td>
			<td>Order reference number</td>
		</tr>
		<tr>
			<th>MinQty</th>
			<td>Y</td>
			<td>Order amount</td>
		</tr>
		<tr>
			<th>OrdType</th>
			<td>Y</td>
			<td>Order type:<br>
				1=Market<br>
				2=Limit
			</td>
		</tr>
		<tr>
			<th>Price</th>
			<td>Y</td>
			<td>Price</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>Y</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc/cny or ltc/cny</td>
		</tr>
		<tr>
			<th>TransactTime</th>
			<td>Y</td>
			<td>Request time</td>
		</tr>

		<tr>
			<th>OrdType</th>
			<td>Y</td>
			<td>Order Type</td>
		</tr>
	</tbody>
</table>
<b>2.4 ACK/REJECT-ExecutionReport(8)</b>
<p>
	Upon receiving a new order, the server reponds with the ACK/REJECT ExecutionReport(8) message communicating whether
	the order was accepted or rejected.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="14">ExecutionReport(8)</th>
			<th>Account</th>
			<td>Y</td>
			<td>AccessKey</td>
		</tr>
		<tr>
			<th>ClOrdID</th>
			<td>Y</td>
			<td>Order reference number</td>
		</tr>
		<tr>
			<th>MinQty</th>
			<td>Y</td>
			<td>Order amount</td>
		</tr>
		<tr>
			<th>OrderID</th>
			<td>Y</td>
			<td>Order ID</td>
		</tr>
		<tr>
			<th>Price</th>
			<td>N</td>
			<td>Price</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>Y</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc/cny or ltc/cny</td>
		</tr>
		<tr>
			<th>TransactTime</th>
			<td>Y</td>
			<td>Request time</td>
		</tr>
		<tr>
			<th>ExecType</th>
			<td>Y</td>
			<td>Result(NEW for success, REJECT for failed)</td>
		</tr>
		<tr>
			<th>ExecID</th>
			<td>Y</td>
			<td>Executed mark(Error code will be contained if failed)</td>
		</tr>
		<tr>
			<th>OrdStatus</th>
			<td>Y</td>
			<td>Order status</td>
		</tr>
		<tr>
			<th>LeavesQty</th>
			<td>Y</td>
			<td>Quantity of executed orders</td>
		</tr>
		<tr>
			<th>CumQty</th>
			<td>Y</td>
			<td>Order quantity</td>
		</tr>
		<tr>
			<th>AvgPx</th>
			<td>Y</td>
			<td>Average price</td>
		</tr>
	</tbody>
</table>
<b>2.5 OrderCancelRequest(F)</b>
<p>
	The Order Cancel Request(F) message requests the order cancelation.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">OrderCancelRequest(F)</th>
			<th>ClOrdID</th>
			<td>Y</td>
			<td>Newly generated order ID</td>
		</tr>
		<tr>
			<th>OrigClOrdID</th>
			<td>Y</td>
			<td>Requested cancelation ID</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc/cny or ltc/cny</td>
		</tr>
		<tr>
			<th>TransactTime</th>
			<td>Y</td>
			<td>Requested cancelation time</td>
		</tr>

		<tr>
			<th>Side</th>
			<td>N</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>
	</tbody>
</table>
<b>2.6 OrderCancelReject(9)</b>
<p>
	The Order Cancel Reject(9) is issued upon receipt of Order Cancel Request(F) message which cannot be honored.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">OrderCancelReject(9)</th>
			<th>ClOrdID</th>
			<td>Y</td>
			<td>Requested cancelation ID</td>
		</tr>
		<tr>
			<th>OrderID</th>
			<td>Y</td>
			<td>Order reference number</td>
		</tr>

		<tr>
			<th>OrigClOrdID</th>
			<td>Y</td>
			<td>Order reference number</td>
		</tr>
		<tr>
			<th>OrdStatus</th>
			<td>Y</td>
			<td>Order status</td>
		</tr>
		<tr>
			<th>TransactTime</th>
			<td>Y</td>
			<td>Rejection time</td>
		</tr>
		<tr>
			<th>Text</th>
			<td>N</td>
			<td>Remarks</td>
		</tr>
	</tbody>
</table>

<b>2.7 Order Mass Status Request(AF)</b>
<p>
	Order Mass Status Request(AF) message is used for requesting and echoing back the order status incrementally.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Order Mass Status Request(AF)</th>
			<th>Account</th>
			<td>N</td>
			<td>AccessKey</td>
		</tr>
		<tr>
			<th>MassStatusReqID</th>
			<td>Y</td>
			<td>Client-assigned unique ID of the request.</td>
		</tr>
		<tr>
			<th>MassStatusReqType</th>
			<td>Y</td>
			<td>Specifies the scope of the mass status request.</td>
		</tr>

	</tbody>
</table>
<b>2.8 Execution Report(8)</b>
<p>
	Server echoes back detailed Execution Report(8) message if request received.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="17">Execution Report(8)</th>
			<th>Account</th>
			<td>Y</td>
			<td>AccessKey</td>
		</tr>
		<tr>
			<th>CIOrdID</th>
			<td>Y</td>
			<td>Submit original value assigned by the client.</td>
		</tr>
		<tr>
			<th>OrderID</th>
			<td>Y</td>
			<td>Order reference number</td>
		</tr>
		<tr>
			<th>AvgPx</th>
			<td>Y</td>
			<td>Average executed price.</td>
		</tr>
		<tr>
			<th>CumQty</th>
			<td>Y</td>
			<td>Total executed quantity.</td>
		</tr>
		<tr>
			<th>OrderQty</th>
			<td>Y</td>
			<td>Quantity of the original order.</td>
		</tr>
		<tr>
			<th>OrdType</th>
			<td>Y</td>
			<td>Mirrors the value from the original order.</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>Y</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>
		<tr>
			<th>OrdStatus</th>
			<td>Y</td>
			<td>Order status</td>
		</tr>
		<tr>
			<th>Price</th>
			<td>N</td>
			<td>Price</td>
		</tr>
		<tr>
			<th>TransactTime</th>
			<td>N</td>
			<td>Report time</td>
		</tr>
		<tr>
			<th>ExecID</th>
			<td>N</td>
			<td>Unique message identifier</td>
		</tr>
		<tr>
			<th>ExecType</th>
			<td>Y</td>
			<td>Report description</td>
		</tr>
		<tr>
			<th>LeavesQty</th>
			<td>Y</td>
			<td>Executed amount</td>
		</tr>
		<tr>
			<th>TotNumReports</th>
			<td>Y</td>
			<td>Amount of report</td>
		</tr>
		<tr>
			<th>Text</th>
			<td>N</td>
			<td>Remarks</td>
		</tr>
	</tbody>
</table>
<b>2.9 OrderStatusRequest(H)</b>
<p>
	Server echoes the single detailed order status if request received.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="17">OrderStatusRequest(H)</th>
			<th>Account</th>
			<td>N</td>
			<td>AccessKey</td>
		</tr>

		<tr>
			<th>ClOrdID</th>
			<td>Y</td>
			<td>Order ID</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>BTC/LTC</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>Y</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>

	</tbody>
</table>
<b>2.10 HuobiOrderInfoResponse(Z1003)</b>
<p>
	Results can be echoed back if request received.
</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="17">HuobiOrderInfoResponse(Z1003)</th>
			<th>Symbol</th>
			<td>N</td>
			<td>BTC/LTC</td>
		</tr>
		<tr>
			<th>OrderID</th>
			<td>Y</td>
			<td>Order ID</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>N</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>
		<tr>
			<th>Price</th>
			<td>Y</td>
			<td>Price</td>
		</tr>
		<tr>
			<th>OrdStatus</th>
			<td>Y</td>
			<td>Order status(0- Unfilled 1- Partially filled 2- Filled 4- Cancelled)</td>
		</tr>
		<tr>
			<th>Quantity</th>
			<td>Y</td>
			<td>Order amount</td>
		</tr>
		<tr>
			<th>ProcessedPrice</th>
			<td>Y</td>
			<td>Average filed price</td>
		</tr>
		<tr>
			<th>ProcessedAmount</th>
			<td>Y</td>
			<td>Processed amount</td>
		</tr>
		<tr>
			<th>Vot</th>
			<td>Y</td>
			<td>Volume</td>
		</tr>
		<tr>
			<th>Fee</th>
			<td>Y</td>
			<td>Fee</td>
		</tr>
		<tr>
			<th>Total</th>
			<td>Y</td>
			<td>Total volume</td>
		</tr>
	</tbody>
</table>

<h4 id="con_2">Error Code</h4>

<p style="color: red;">Encrypted parameters sorted by a to z when sign generates.</p>
<p>All JSON errors will be echoed back when request fails or unexpected errors exist.</p>
<table class="table table-bordered">
<thead>
<tr>
	<th>code</th>
	<th>message</th>
</tr>
</thead>
<tbody>
<tr>
	<th>1</th>
	<td>Server error</td>
</tr>
<tr>
	<th>2</th>
	<td>Not enough CNY</td>
</tr>
<tr>
	<th>3</th>
	<td>Restart failed</td>
</tr>
<tr>
	<th>4</th>
	<td>Trade over</td>
</tr>
<tr>
	<th>5</th>
	<td>Account locked</td>
</tr>
<tr>
	<th>10</th>
	<td>Not enough BTC</td>
</tr>
<tr>
	<th>11</th>
	<td>Not enough LTC</td>
</tr>
<tr>
	<th>26</th>
	<td>Order is not exist</td>
</tr>
<tr>
	<th>32</th>
	<td>Not enough balance</td>
</tr>
<tr>
	<th>41</th>
	<td>Filled order, unable to modify</td>
</tr>
<tr>
	<th>42</th>
	<td>Order has been cancelled, unable to modify</td>
</tr>
<tr>
	<th>44</th>
	<td>Price is too low</td>
</tr>
<tr>
	<th>45</th>
	<td>Price is too high</td>
</tr>
<tr>
	<th>46</th>
	<td>Minimum amount is 0.001</td>
</tr>
<tr>
	<th>47</th>
	<td>Exceed the limit amount</td>
</tr>
<tr>
	<th>48</th>
	<td>Minimum buy amount is 1 CNY</td>
</tr>
<tr>
	<th>49</th>
	<td>Minimum BTC buy amount is 0.001</td>
</tr>
<tr>
	<th>50</th>
	<td>LTC buy price cannot be 10% higher than market price</td>
</tr>
<tr>
	<th>51</th>
	<td>Minimum LTC buy amount is 0.01</td>
</tr>
<tr>
	<th>52</th>
	<td>Minimum BTC buy amount is 0.001</td>
</tr>
<tr>
	<th>53</th>
	<td>Minimum LTC sell amount is 0.01</td>
</tr>
<tr>
	<th>54</th>
	<td>LTC sell price cannot be 10% lower than market price</td>
</tr>
<tr>
	<th>55</th>
	<td>BTC buy price cannot be 10% higher than market price</td>
</tr>
<tr>
	<th>56</th>
	<td>BTC sell price cannot be 10% lower than market price</td>
</tr>
<tr>
	<th>64</th>
	<td>Invalid request</td>
</tr>
<tr>
	<th>65</th>
	<td>Invalid method</td>
</tr>
<tr>
	<th>66</th>
	<td>Invalid access key</td>
</tr>
<tr>
	<th>67</th>
	<td>Invalid private key</td>
</tr>
<tr>
	<th>68</th>
	<td>Invalid price</td>
</tr>
<tr>
	<th>69</th>
	<td>Invalid amount</td>
</tr>
<tr>
	<th>70</th>
	<td>Invalid POST time</td>
</tr>
<tr>
	<th>71</th>
	<td>Overflowed requests</td>
</tr>
<tr>
	<th>87</th>
	<td>Buy price cannot be 1% higher than market price when trading amount is less than 0.1 BTC</td>
</tr>
<tr>
	<th>88</th>
	<td>Sell price cannot be 1% lower than market price when trading amount is less than 0.1 BTC</td>
</tr>
<tr>
	<th>89</th>
	<td>Buy price cannot be 1% higher than market price when trading amount is less than 0.1 BTC</td>
</tr>
<tr>
	<th>90</th>
	<td>Sell price cannot be 1% lower than market price when trading amount is less than 0.1 BTC</td>
</tr>
<tr>
	<th>91</th>
	<td>Invalid type</td>
</tr>
<tr>
	<th>92</th>
	<td>Buy price cannot be higher 10% than market price.</td>
</tr>
<tr>
	<th>93</th>
	<td>Sell price cannot be lower 10% than market price.</td>
</tr>
<tr>
	<th>95</th>
	<td>wrong input for 5 times, withdrawal is unavailable for 24 hours.</td>
</tr>
<tr>
	<th>96</th>
	<td>Too many wrong inputs</td>
</tr>
<tr>
	<th>97</th>
	<td>Payment password required</td>
</tr>
<tr>
	<th>98</th>
	<td>The order is not exist</td>
</tr>
<tr>
	<th>107</th>
	<td>Order is already exist</td>
</tr>
<tr>
	<th>110</th>
	<td>Buy price is rounded to 2 decimal places</td>
</tr>
<tr>
	<th>111</th>
	<td>Buy amount is rounded to 4 decimal places</td>
</tr>
<tr>
	<th>112</th>
	<td>Sell price is rounded to 2 decimal places</td>
</tr>
<tr>
	<th>113</th>
	<td>sell amount is rounded to 4 decimal places</td>
</tr>
<tr>
	<th>114</th>
	<td>Maximum buy volume is 1,000,000 CNY</td>
</tr>
<tr>
	<th>119</th>
	<td>Maximum BTC trading amount is 500</td>
</tr>
<tr>
	<th>220</th>
	<td>Maximum LTC trading amount is 20,000</td>
</tr>
</tbody>
</table>


<h5 id="con_3">3. Market Data Interface</h5>
<b>3.1 MarketDataRequest(V)</b>
<p>Server pushes subscripted messages in 3 different configurations:</p>
<p>1. Order book requests (NoMDEntryTypes&lt;267&gt;=2,MDEntryType&lt;269&gt; are 0 and1)</p>
<p>2. Real-time trading requests (NoMDEntryTypes&lt;267&gt;=1,MDEntryType&lt;269&gt; is 2)</p>
<p>3. 24h ticker requests (NoMDEntryTypes&lt;267&gt;=6,MDEntryType&lt;269&gt; is 4,5,7,8,9,B)</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">MarketDataRequest(V)</th>
			<th>&lt;NoRelatedSym&gt;</th>
			<td>Y</td>
			<td>Repeating group NoRelatedSym, always 1.</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc/cny or ltc/cny(customized by Huobi)</td>
		</tr>
		<tr>
			<th>MDReqID</th>
			<td>Y</td>
			<td>Unique ID assigned to this request or disable subscription by previous MarketDataRequest ID.</td>
		</tr>
		<tr>
			<th>SubscriptionRequestType</th>
			<td>Y</td>
			<td>0 = Snapshot<br>
				1 = Snapshot + Updates(subscribed)<br>
				2 = Disable previous Snapshot + Updates(equal to cancel subscription)
			</td>
		</tr>
		<tr>
			<th>MarketDepth</th>
			<td>Y</td>
			<td>Applicable when update requests. <br>
				0 = Filled orders By Server<br>
				N = (1-150)Number of Depth Orders
			</td>
		</tr>
		<tr>
			<th>&lt;NoMDEntryTypes&gt;</th>
			<td>Y</td>
			<td>Number of entity types</td>
		</tr>
		<tr>
			<th>MDEntryType</th>
			<td>Y</td>
			<td><p>MDEntryType.BID, MDEntryType.OFFER must be included in the subscription of pushing market depth
				data(marketDepthTop)</p>

				<p> MDEntryType.TRADE must be included in the subscription of pushing trading data(tradeDetail)</p>
				<p>MDEntryType.OPENING_PRICE, MDEntryType.CLOSING_PRICE, MDEntryType.TRADING_SESSION_HIGH_PRICE,
					MDEntryType.TRADING_SESSION_LOW_PRICE, MDEntryType.TRADING_SESSION_VWAP_PRICE, MDEntryType.TRADE_VOLUME
					must be included in the subscription of pushing market data(marketOverview)</p></td>
		</tr>
	</tbody>
</table>
<b>3.2 MarketDataSnapshotFullRefresh(W)</b>
<p>Server pushes MarketDataSnapshotFullRefresh(W) data in real time after market data is being subscripted.</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="8">MarketDataSnapshotFullRefresh(W)</th>
			<th>OrigTime</th>
			<td>Y</td>
			<td>Response time</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc/cny or ltc/cny</td>
		</tr>
		<tr>
			<th>MDReqID</th>
			<td>N</td>
			<td>Request ID</td>
		</tr>
		<tr>
			<th>&lt;NoMDEntries&gt;</th>
			<td>Y</td>
			<td>Market data group</td>
		</tr>
		<tr>
			<th>WV</th>
			<td>Y</td>
			<td>0=Bid<br>
				1=Offer<br>
				2=Trade<br>
				4=OpeningPrice<br>
				5=ClosingPrice<br>
				6=Trading Session High Price&lt;44&gt;<br>
				7= Trading Session Low Price&lt;44&gt;<br>
				8= Trading Session VWAP Price&lt;44&gt;
			</td>
		</tr>
		<tr>
			<th>MDEntryPx</th>
			<td>N</td>
			<td>Filled price</td>
		</tr>
		<tr>
			<th>MDEntrySize</th>
			<td>N</td>
			<td>Trading amount</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>N</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>
	</tbody>
</table>
<b>Exception [Reject(msgtype=3)]</b>

<p>Acceptor echoes back message when exception occurs.</p>
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="8">Reject(msgtype=3)</th>
			<th>RefSeqNum</th>
			<td>Y</td>
			<td>Number of sending message in quickfix framework, automatically generated.</td>
		</tr>
		<tr>
			<th>Text</th>
			<td>Y</td>
			<td>Exception body text</td>
		</tr>
	</tbody>
</table>

<h5 id="con_4">API Instances</h5>
<b>Fix server address(If you need a develop server, trial server, private channel or SSL certificates, please contact
	our personnel)</b>
<p>FIX-MARKET: 106.38.234.75:5000</p>
<p>FIX-TRADE: 106.38.234.75:5001</p>
<b>Huobi FixCA certificates, SSL-private keys, Fix protocol</b>
<p><a href="https://news.huobi.com/download/huobifix_pack.zip">Download</a></p>
<b>QuickFixJ instances</b>
<p><a href="https://news.huobi.com/download/huobi_quickfixj_client_demo.zip">Download</a></p>


