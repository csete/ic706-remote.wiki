This page describes the message types used in the IC-706 remote client and server, and how they are processed by the applications. The message types are listed in [[common.h|https://github.com/csete/ic706-remote/blob/master/common.h]] (PKT_TYPE_xyz) and include:

1. Native ICOM messages exchanged between the radio and the panel
2. Messages introduced for client/server communication
3. Flags used to indicate special events.

## Native ICOM messages

## Client/server messages

## Special flags

### 0xFA: Message is incomplete
This flag is used internally to indicate that the read() did not result in a complete message. This is usually the case when reading the from the UART. Both the server and the client applications use this information to continue reading from the UART before processing the message.

### 0xFB: End of session
When the radio and the control panel is powered off a single 0x00 is sent both ways. This flag is used to signal this event internally in the application.

Currently, the server uses this information to to stop sending keep-alive messages to the radio.

### 0xFC: End of file (EOF)
We use this flag indicate that 0-bytes have been read from the file descriptor. Currently, the client and the server use this on the network socket to detect when the connection has been lost or closed by the remote end.

### 0xFE: Unknown message type
This flag is used to indicate that the last read message is of unknown type. Such messages are discarded by both the client and the server.

### 0xFF: Invalid message type
This flag is used to indicate that the last read message does not have the expected format. Such messages are discarded by both the client and the server.
