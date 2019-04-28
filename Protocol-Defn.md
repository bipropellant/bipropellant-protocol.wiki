Each message is restricted to 255 bytes of data so that an umambiguous length byte can be used.

At the lowest level, every message has the structure (represented by PROTOCOL_MSG2 in protocol.h):

```
SOM (02)
CI (incrementing continuity indicator)
LEN (len of DATA in bytes: 0-255)
DATA (data bytes of message).
CS (checksum = 0 - (CI + LEN + sum of DATA))
```

This message structure is used to carry commands and data in the DATA portion.

The first byte of the DATA portion is the CMD byte.

Currently defined CMD values are:

#define PROTOCOL_CMD_ACK 'A'
#define PROTOCOL_CMD_NACK 'N'
#define PROTOCOL_CMD_TEST 'T'
#define PROTOCOL_CMD_TESTRESPONSE 't'
#define PROTOCOL_CMD_REBOOT 'B'
#define PROTOCOL_CMD_UNKNOWN '?'
#define PROTOCOL_CMD_READVAL 'R'
#define PROTOCOL_CMD_WRITEVAL 'W'



