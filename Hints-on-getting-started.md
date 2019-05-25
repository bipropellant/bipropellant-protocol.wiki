# Starting up
Whenever I start a session with the hoverboard, the first thing i do is disable the poweroff timer.
This can be done from the ascii protocol by sending:
```
unlockASCII\n
P\n
```
and will stop your board from screaming at you after a few minutes of non action, and then powering down.

# Ascii protocol help:
send
`?\n`
to list commands.

# First motion:
using the ascii protocol, send
`I\n`
to enable immmediate commands.



# First machine protocol tests:
Send cmd 'T' with some data, and expect a msg 't' back with the same data.

# machine protocol motion:
Ref Setting speed rather than incrementing; you can;t do this via the ASCII protocol, you must use the machine protocol.

So, there are two options:
1/ to set PID controlled speed demand in mm/s, use subcmd 03 to set 'speedData'.
send a message containing the first two longs only (unless you want to change the max power settings).
This will enable PID controlled speed on write.

2/ to set PWM directly (no PID control), use subcmd 0x0D or 0x0E to set 'PWMData'.
send a message containing the first two longs only (unless you want to change the max power settings).
This will enable PWM write.

