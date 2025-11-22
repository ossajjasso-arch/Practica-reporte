# Practica-reporte de Diego  
```Hola```
## Hola Mundo
1. A
2. b
3. c

- d
- e
- f
### Adios Mundo
```
#include "DHTesp.h"
#include <LiquidCrystal_I2C.h>

const int DHT_PIN = 15;
DHTesp dhtSensor;


void setup() {

  Serial.begin(115200);
  dhtSensor.setup(DHT_PIN, DHTesp::DHT22);
}

void loop() {

  TempAndHumidity  data = dhtSensor.getTempAndHumidity();
  Serial.println("Temp: " + String(data.temperature, 1) + "°C");
  Serial.println("Humidity: " + String(data.humidity, 1) + "%");
  Serial.println("---");
  delay(1000);
}

```
![](https://github.com/ossajjasso-arch/Practica-reporte/blob/main/images.jpg?raw=true)
