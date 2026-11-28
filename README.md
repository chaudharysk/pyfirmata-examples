# pyFirmata Experiments

Small experiments in extending Python-to-Arduino communication using the Firmata protocol. This repository is part of my earlier ARBD1 hardware development work.

## Examples

- [Echo String](Echo%20String/): experiments with string communication between Python and Arduino.
- [Command and data exchange](Code%20to%20send%20command%20and%20data%20to%20Arduino%20and%20Receive%20Data/): custom SysEx messages and modified Firmata firmware.
- [Custom callback](myCallback/): a Python message handler and Arduino example.
- [Reference links](imp%20pyfirmata%20links.txt): original notes and third-party resources.

The examples require a compatible Arduino board, serial connection and Firmata implementation. Check the imports and firmware in each example before running it with your hardware.

See also [ARBD1 control library](https://github.com/chaudharysk/ArBd1Firmata).
