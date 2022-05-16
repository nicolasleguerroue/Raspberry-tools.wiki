# Informations

## Array of LED

There is an array of 8 leds on the shield, each LED is representing a status of service or application

## Led status

1. LED 1 : Temperature (T)

| LED 0 : Temperature   |
| Value    |   LED color   |
|----------|:-------------:|
| T <= 55°C |  <span style='background-color:green;'>__</span> |
| 55°C < T <= 70°C |    centered   |
| T > 70°C | right-aligned |


2. LED 2 : CPU usage (cpu) in %

   - If cpu < 10%, LED is green
   - If 10% <= cpu < 60%, LED is orange
   - If CPU load is above 60%, the LED is red

