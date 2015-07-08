# Current consumption
* Using firmware version 1.20
* 3.3V

| Operating state  | Current consumption at 3.3V | Current consumption at 1.8V
|---|---|---|
| active (no RF command or connection)  |  2.26mA |  |
| after executing "O" command, SW-pin high  | 3.3uA  |  |
| after disconnecting SW-pin  |  1.1uA |  |

Current drops almost accordingly to dropping the voltage to 1.8V