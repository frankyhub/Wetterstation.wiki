<a name="oben"></a>

## Wetterdaten abfragen

Für die Abfrage der Wetterdaten erzeugen wir unter der URL

https://home.openweathermap.org/users/sign_up

einen Account und einen API-Schlüssel. Ein API-Schlüssel ist ein verschlüsselter String, der die Wetterdaten ohne Login abruft und so anonym auf die Wetterdaten des OpenWeatherMap.org-Servers zugreift.

Alternativ stehen auch weitere Wetterdienste zur Verfügung, z.B. weatherstack.com. Für die Abfrage müssen im Programm der API-Schlüssel und die JSON-Daten angepasst werden.

## OpenWeather Account

Unter URL https://home.openweathermap.org/users/sign_up einen Account eröffnen.

![Bild](https://github.com/frankyhub/Wetterstation/blob/main/png/10wetter.png)


Einen API-Schlüssel erzeugen und kopieren.

![Bild](https://github.com/frankyhub/Wetterstation/blob/main/png/11wetter.png)

Die Temperatrurdaten werden ab dem absoluten Nullpunkt von -273,15 °C angezeigt.

Die Zeiten (sunrise und sunset) werden im unixtimestamp angezeigt. Umrechenen mit: https://www.unixtimestamp.de/?


Die Wetterdaten im Klartext abrufen: https://openweathermap.org/find?q=Tegernsee

![Bild](https://github.com/frankyhub/Wetterstation/blob/main/png/12wetter.png)

Die Wetterdaten auf der Weather-Map anzeigen:

![Bild](https://github.com/frankyhub/Wetterstation/blob/main/png/13wetter.png)

https://openweathermap.org/weathermap?basemap=map&cities=true&layer=temperature&lat=47.7097&lon=11.7527&zoom=12

Die Windrichtung bestimmen:

![Bild](https://github.com/frankyhub/Wetterstation/blob/main/png/14wetter.png)

C++ Wetterdaten im Seriellen Monitor anzeigen.


```C++
/*************************************************************************************************
                                      PROGRAMMINFO
**************************************************************************************************
Funktion: ESP32 WWetterdaten
**************************************************************************************************
Version: 05.07.2021
**************************************************************************************************
Board: ESP32vn IoT UNO V1.0.4
**************************************************************************************************
C++ Arduino IDE V1.8.13
**************************************************************************************************
Einstellungen:
https://dl.espressif.com/dl/package_esp32_index.json
http://dan.drown.org/stm32duino/package_STM32duino_index.json
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json
 **************************************************************************************************/

#include <WiFi.h>
#include <HTTPClient.h>
#include <Arduino_JSON.h>

const char* ssid = "xxx";
const char* password = "xxx";

String openWeatherMapApiKey = "Hier deinen API eintragen";
String city = "Tegernsee";
String countryCode = "DE";

unsigned long lastTime = 0;
// Timer set to 10 Minuten (600000)
//unsigned long timerDelay = 600000;
// Set timer to 10 Sekunden (10000)
unsigned long timerDelay = 10000;

String jsonBuffer;

void setup() {
  Serial.begin(115200);

  WiFi.begin(ssid, password);
  Serial.println("Verbinde");
  while(WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.print("Verbunden mit IP Addresse: ");
  Serial.println(WiFi.localIP());

  Serial.println("Timer ist auf 10 Sekunden eingestellt.");
}

void loop() {
  if ((millis() - lastTime) > timerDelay) {
    // Check WiFi Status
    if(WiFi.status()== WL_CONNECTED){
      String serverPath = "http://api.openweathermap.org/data/2.5/weather?q=" + city + "," + countryCode + "&APPID=" + openWeatherMapApiKey;

      jsonBuffer = httpGETRequest(serverPath.c_str());
      Serial.println(jsonBuffer);
      JSONVar myObject = JSON.parse(jsonBuffer);

        if (JSON.typeof(myObject) == "undefined") {
        Serial.println("Eingabe fehlgeschlagen!");
        return;
      }
      ktemp=(myObject["main"]["temp"]);
//      Serial.print("JSON object = ");
      Serial.println("Meine Wetterdaten");
      Serial.print("Ort: ");
      Serial.println(myObject["name"]);
      Serial.print("Temperatur: ");
//      Serial.println(myObject["main"]["temp"]);
      Serial.print(ktemp-273);
      Serial.println(" Â°C ");
      Serial.print("Luftdruck: ");
      Serial.print(myObject["main"]["pressure"]);
      Serial.println(" hPa");
      Serial.print("Luftfeuchte: ");
      Serial.print(myObject["main"]["humidity"]);
      Serial.println(" % ");
      Serial.print("Wind Geschwindigkeit: ");
      Serial.print(myObject["wind"]["speed"]);
      Serial.println(" m/s ");
    }

    else {
      Serial.println("WiFi Disconnected");
    }
    lastTime = millis();
  }
}

String httpGETRequest(const char* serverName) {
  WiFiClient client;
  HTTPClient http;

  // Domain-Name
  http.begin(client, serverName);

  // HTTP POST request 200=OK
  int httpResponseCode = http.GET();

  String payload = "{}";

  if (httpResponseCode>0) {
    Serial.print("HTTP-Antwort Code: ");
    Serial.println(httpResponseCode);
    payload = http.getString();
  }
  else {
    Serial.print("Error code: ");
    Serial.println(httpResponseCode);
  }

  http.end();

  return payload;
}
```



---

<div style="position:absolute; left:2cm; ">   
<ol class="breadcrumb" style="border-top: 2px solid black;border-bottom:2px solid black; height: 45px; width: 900px;"> <p align="center"><a href="#oben">nach oben</a></p></ol>
</div>  

---

