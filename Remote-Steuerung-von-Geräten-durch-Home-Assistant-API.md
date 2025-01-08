### API Integration
Die Home Assistant [`api`](https://developers.home-assistant.io/docs/api/rest/) Integration stellt eine RESTful API zur Verfügung. Damit können Daten ausgelesen und Smart-Home Geräte gesteuert werden.
Die Integration ist standardmäßig deaktiviert und muss in der `configuration.yaml` aktiviert werden.

>[!TIP]
>Anwendungszweck: Ich benutze [Positron](https://github.com/agustinmista/positron) um Home Assistant mit Tastaturbefehlen zu steuern. Positron erkennt die Tastaturbefehle und kommuniziert über die REST API mit Home Assistant

### API Request
Eine API Request sieht zum Beispiel so aus:
```turn_light_on:
  url: http://localhost:8123/api/states/light.study_light
  method: POST
  headers:
    authorization: 'Bearer TOKEN'
    content-type: 'application/json'
  payload: '{"state":"on"}'
```
Diese Request schaltet ein Licht an, indem der Status der Lichtentität auf `on` gesetzt wird.

### Sicherheit
Jede API Request muss einen `Long-Lived Access Token` enthalten. Der Token stellt sicher, dass nicht jeder einfach Befehle an den Home Assistant schicken kann. Diese Tokens können in der Weboberfläche von Home Assistant verwaltet werden.
>[!CAUTION]
>Weiterhin sollte der Port, über den die API erreichbar ist nicht exposed sein. Wenn ein Zugriff von außerhalb des Heimnetzwerks erwünscht ist, sollte das mit VPN Lösungen wie [WireGuard](https://www.wireguard.com/) ermöglicht werden.

### Fazit
In den meißten Fällen sollte die Home Assistant API kein Sicherheitsrisiko darstellen. Die Integration ist standardmäßig deaktiviert und kann nur durch das manuelle editieren einer Konfigurationsdatei aktiviert werden. Solange User vertrauensvoll mit ihren API Tokens umgehen und den Port nicht freigeben scheint ein Angriff unmöglich.