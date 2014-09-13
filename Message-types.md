This page describes the message types used in the IC-706 remote client and server, and how they are processed by the applications. The message types are listed in [[common.h|https://github.com/csete/ic706-remote/blob/master/common.h]] (PKT_TYPE_xyz) and include:

1. Native ICOM messages exchanged between the radio and the panel
2. Messages introduced for client/server communication
3. Flags used to indicate special events.

### Native ICOM messages
These messages are sent between the radio and the front panel when there is a direct connection between them. In order to ensure efficient network usage the client and the server must process these messages and only send them when and if it is necessary.

The primary source for decoding these messages has been [[this wiki page|http://ok1zia.nagano.cz/wiki/Front_panel_IC-706]] by OK1ZIA.

The messages start with 0xFE, followed by a single byte specifying the message type, followed by a number of data bytes, and ending with 0xFD. For example, the sequence `0xFE 0x5C 0x32 0x33 0xFD` is a message of type 0x5C with data 0x32 0x33.

#### 0x00: PTT and headphone jack
This message is sent from the front panel to the radio whenever one of the following events occur:

* PTT pressed or released
* Headphone jack plugged in or out

This message has a single data byte where bit 0 indicates the PTT status and bit 1 indicates the headphone jack status:
<pre>
FE 00 00 FD    ; PTT OFF (RX), headphone jack out
FE 00 01 FD    ; PTT ON  (TX), headphone jack out
FE 00 02 FD    ; PTT OFF (RX), headphone jack in
FE 00 03 FD    ; PTT ON  (TX), headphone jack in
</pre>
This message is forwarded by both client and server without any further processing, but this will probably change in the future.

#### 0x00: Front panel settings?
There appears to be another message with type 0x00 sent by the panel at regular intervals (not always though).
<pre>
FE 00 00 00 00 00 00 01 F7 00 82 EF 80 00 FD
</pre>

I could identify the values AF, RF/SQL, M-CH and Shift values in bytes 6, 7, 8 and 9. When the RF/SQL button is at max there is an extra 0x0E between byte 7 and 8.

#### 0x01: Buttons 1
This message is sent whenever a button from [[group 1|http://ok1zia.nagano.cz/wiki/Front_panel_IC-706#0x02_Buttons_1]] is pressed. This message is forwarded by both the client and the server without any further processing.

#### 0x02: Buttons 2
This message is sent whenever a button from [[group 2|http://ok1zia.nagano.cz/wiki/Front_panel_IC-706#0x02_Buttons_2]] is pressed. This message is forwarded by both the client and the server without any further processing.

#### 0x03: Tuning knob
This message is sent whenever the [[main tuning know|http://ok1zia.nagano.cz/wiki/Front_panel_IC-706#0x03_Tune]] is turned. This message is forwarded by both the client and the server without any further processing.

#### 0x05: Volume knob state
This message is sent whenever the [[volume knob|http://ok1zia.nagano.cz/wiki/Front_panel_IC-706#0x05_Volume]] state changes. This message is forwarded by both the client and the server without any further processing.

#### 0x06: RF/SQL knob state
This message is sent whenever the [[RF/SQL knob|http://ok1zia.nagano.cz/wiki/Front_panel_IC-706#0x06_RF.2FSQL]] state changes. This message is forwarded by both the client and the server without any further processing.

#### 0x07: M-CH knob state
This message is sent whenever the [[M-CH knob|http://ok1zia.nagano.cz/wiki/Front_panel_IC-706#0x07_M-CH]] state changes. This message is forwarded by both the client and the server without any further processing.

#### 0x08: Shift knob state
This message is sent whenever the [[Shift knob|http://ok1zia.nagano.cz/wiki/Front_panel_IC-706#0x08_SHIFT]] state changes. This message is forwarded by both the client and the server without any further processing.

#### 0x0B: Keep-alive
[[Keep-alive messages|http://ok1zia.nagano.cz/wiki/Front_panel_IC-706#0x0b_Keepalive]] are sent by the front panel every 100 ms. If the radio does not receive a keep-alive message in 200 ms it will turn itself off.

This message is not forwarded over the network because such low latencies can not be guaranteed over a mobile network. Instead, the messages emulated by the server with 150 ms interval. The keep-alive message are only emulated while the radio is powered on.

#### 0x60: Display data
This message is sent periodically by the radio and is believed to contain [[LCD data|http://ok1zia.nagano.cz/wiki/Front_panel_IC-706#0x60_Display]]. At the present time the message is forwarded without any processing.

The message appears to be sent 2-3 times per second when nothing happens, i.e. it contains the same data). When something changes (button press, know turn, S-meter) the data is sent whenever the event occurs. Thus we can save a lot of network traffic by caching the messages and only sending them:

1. With a period of several seconds when nothing changes
2. Only few times per second when repeating events occur.

#### 0xF0, 0xF1: Power-on hand shake
These messages are sent back and forth in a sequence depending on which unit is powered on first. Normally, it is the radio that is powered on first and then switches on the 8V supply for the front panel; however, in a remote control setup the front panel is powered separately.

The exact sequence of the hand shake is not known, but we know that the initiator expects response in a fraction of a second. Therefore, this handshake must be emulated fro both the radio and the front panel.

The following sequence has been found to work on either side:

* If received message is `FE F0 FD` respond with `FE F0 FD` then with `FE F1 FD`
* If received message is `FE F1 FD` respond with `FE F1 FD`


### Client/server messages
These messages have been introduced for client/server communication.

#### 0xA0: Power on / off
This message is sent from the client to the server whenever the power button is pressed. Although the client registers both rising and falling edges of the signal, the message is first sent after the falling edge, i.e. when the button has been released.

The message format is similar to the one used for buttons:
<pre>
FE A0 01 FD    ; turn power on
FE A0 00 FD    ; turn power off
</pre>


### Special flags
The special flags do not represent actual messages sent over the net or UARTs, they are only used internally within the client and the server applications to signal specific events.

#### 0xFA: Message is incomplete
This flag is used internally to indicate that the read() did not result in a complete message. This is usually the case when reading the from the UART. Both the server and the client applications use this information to continue reading from the UART before processing the message.

#### 0xFB: End of session
When the radio and the control panel is powered off a single 0x00 is sent both ways. This flag is used to signal this event internally in the application.

Currently, the server uses this information to to stop sending keep-alive messages to the radio.

#### 0xFC: End of file (EOF)
We use this flag indicate that 0-bytes have been read from the file descriptor. Currently, the client and the server use this on the network socket to detect when the connection has been lost or closed by the remote end.

#### 0xFE: Unknown message type
This flag is used to indicate that the last read message is of unknown type. Such messages are discarded by both the client and the server.

#### 0xFF: Invalid message type
This flag is used to indicate that the last read message does not have the expected format. Such messages are discarded by both the client and the server.
