# CW
## send_cw
Send a canned message in CW.

Options:
* text: the message that will be send in CW

Example:
```
{"type": "send_cw", "channel": 1, "key": 16, "trx": 0, "options": {"text": "vvv vvv vvv vvv vvv vvv vvv vvv ar"}}
```
## stop_cw
Stop the active CW transmission.

Example:
```
{"type": "stop_cw", "channel": 1, "key": 20, "trx": 0}
```
## cw_speed
Set the speed for CW transmission.

Options:
* control: defines the kind of control, either `encoder`, or `poti`

Example:
```
{"type": "cw_speed", "channel": 1, "key": 3, "trx": 0, "options": {"control": "encoder"}}
```
# Filter
# Audio
# Modulation
# Transmitting
# VFO
