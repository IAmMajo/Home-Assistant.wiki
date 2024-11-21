# Einleitung
In diesem Eintrag werden potentielle Gefahren bei Home Assistant Systemen geschildert und an manchen Punkten lassen sich Realitätsbeispiele anführen.

# Angriff auf unsichere Konfigurationen
**Offene Ports und unsichere Authentifizierung:** Viele Home Assistant-Installationen werden ohne zusätzliche Sicherheitsmaßnahmen direkt über das Internet zugänglich gemacht. Angreifer nutzen oft offene Ports (Portscan) oder unsichere Passwörter (Brute-Force) aus, um Zugriff auf Systeme zu erhalten.

>[!NOTE]
>**Shodan-Scans** haben zahlreiche Home Assistant-Instanzen gefunden, die über Standard-Ports wie 8123 erreichbar waren und keine starke Authentifizierung nutzten.
>**Shodan** ist ein Browser, der dazu entwickelt wurde direkt nach IoT-Geräten zu suchen.

# Add-Ons
Einige von der Community erstellte Add-ons oder Integrationen können Sicherheitslücken enthalten. Ein populäres Add-on könnte beispielsweise nicht sicher programmiert sein und einem Angreifer ermöglichen, Zugriff auf das gesamte System zu erhalten.

# Phishing
Benutzer, die dieselben Passwörter für verschiedene Dienste nutzen, werden häufig Opfer von **Credential Stuffing**. Ein Angreifer könnte mit gestohlenen Zugangsdaten von anderen Plattformen versuchen, Home Assistant zu kompromittieren.

>[!NOTE]
>Wenn ein User für mehrere Dienste das selbe Passwort verwendet ist es leichter an verschiedene Dienste einer Person zu gelangen. Darunter vielleicht auch Home Assistant. Hier spricht man von **Credential Stuffing**.

# Über IoT-Geräte
**Mirai-Botnet und ähnliche Angriffe:** Solche Angriffe zielen oft auf IoT-Geräte mit schwacher Sicherheitskonfiguration, darunter auch Systeme, die über Home Assistant gesteuert werden. Diese Malware kann die Geräte für DDoS-Angriffe nutzen.

# Alte Versionen von Home Assistant
>[!NOTE]
>In älteren Versionen von Home Assistant gab es Sicherheitslücken, wie etwa eine XSS-Schwachstelle (Cross-Site Scripting) in der Weboberfläche, die es einem Angreifer ermöglichen konnte, schädlichen Code auszuführen, wenn ein Nutzer eine präparierte URL öffnete.

# Wie kann Home Assistant abgesichert werden? 
**Regelmäßige Updates:** Home Assistant veröffentlicht regelmäßig Updates, die Sicherheitslücken schließen.
**Zwei-Faktor-Authentifizierung (2FA):** Wird dringend empfohlen, um unbefugten Zugriff zu verhindern.
**Firewall-Regeln und VPN-Nutzung:** Direkter Internetzugriff sollte vermieden werden; stattdessen sollte ein VPN genutzt werden.
**Sicherheitsüberprüfung von Add-ons:** Nur offizielle oder gut geprüfte Add-ons verwenden.
