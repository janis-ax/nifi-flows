#Übung

##Ziel: Wiederkehrende Verwaltungsaufgaben mit der CLI aus dem NiFi Toolkit erledigen und mit dem curl-Weg vergleichen.

1. Verbinde dich im Terminal in VS Code mit der NiFi CLI

Im VS-Code-Terminal, Anmeldung läuft automatisch:
 
```bash
nifi-cli nifi current-user
nifi-cli nifi cluster-summary
nifi-cli nifi pg-list


2.  Prüfe die Verbindung mit nifi current-user und lies die Root-ID mit nifi get-root-id.
3.  Liste alle Process Groups mit nifi pg-list – einmal mit -ot simple, einmal mit -ot json.
4.  Lege eine Process Group uebung-cli-<TN> an und frage ihren Status ab.
5.  Lege einen Parameter Context uebung-cli-ctx-<TN> mit gruss = Hallo an, weise ihn der Process Group zu und ändere gruss auf Servus.
6.  Exportiere die Process Group und den Parameter Context in JSON-Dateien und öffne sie in VS Code. Wo stehen die Property-Keys aus Übung 4?
7.  Lösche Process Group und Parameter Context wieder.

##Hilfreiche Links
https://nifi.apache.org/docs/nifi-docs/rest-api/

https://nifi.apache.org/nifi-docs/rest-api.html#__Models
