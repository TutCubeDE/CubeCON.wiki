      
# Datenbank erstellen + Beispieldaten importieren
Wenn du dir den Quelltext heruntergeladen hast, findest du im Ordner "sql" eine .sql-Datei um eine bereits existierende Datenbank mit Inhalt zu füllen. Dafür musst du natürlich zuerst eine Datenbank erstellen. Ich empfehle hier den Namen "tutcubede", da dieser auch im Quelltext in der Datei mysql.php in Zeile 6 angegeben wurde. Möchtest du deine Datenbank anders nennen, musst du in dieser Datei in Zeile 6 den Namen entsprechend ändern.
 
Nachdem du deine Datenbank erstellt hast, kannst du die .sql-Datei im Ordner "sql" einfach importieren. Der Import sorgt dafür, dass sämtliche Tabellen mit Beispieldaten erzeugt werden.

## Anmeldung mit Beispiel-User
**User: info@tutcube.de** | **Passwort: tutcubede**

## Eigenen User mit eigenem Passwort erstellen
Wenn du einen eigenen User mit einem eigenen Passwort und einer eigenen E-Mail erstellen möchtest, musst du einen neuen Eintrag in der Tabelle "users" vornehmen. Dazu gehst du in phpmyadmin auf die Tabelle und klickst oben auch "Einfügen". Jetzt füllst du alle Felder entsprechend aus. "user_id" und "session" lässt du allerdings leer! Bei der Spalte "passwort" wählst du rechts daneben als Funktion im Drop-Down "SHA1" aus und trägst in dem Feld daneben (Wert) dein gewünschtes Passwort ein. Dieses wird dann automatisch beim Speichern zu SHA1 gehasht - vergiss es also nicht!