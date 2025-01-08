Die Home Assistant [`api`](https://developers.home-assistant.io/docs/api/rest/) Integration stellt eine RESTful API zur Verfügung. Damit können Daten ausgelesen und Smart-Home Geräte gesteuert werden.
Die Integration ist standardmäßig deaktiviert und muss in der `configuration.yaml` aktiviert werden.

>[!TIP]
>Anwendungszweck: Ich benutze [Positron](https://github.com/agustinmista/positron) um Home Assistant mit Tastaturbefehlen zu steuern. Positron erkennt die Tastaturbefehle und kommuniziert über die REST API mit Home Assistant