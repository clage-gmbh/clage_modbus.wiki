<p align="center"><img src="https://www.clage.com/assets/gfx/logo.svg" alt="CLAGE GmbH" width="150"> <i>Modbus</i></p>

*Für Test und als Referenzimplementierung für die Nutzung der Modbus RTU API eines CLAGE Durchlauferhitzers, wurde ein Werkzeug für die Kommandozeile in Python geschrieben* 
<!-- div class="notranslate" translate="no">(automatically translated versions <a href="https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en-GB&_x_tr_pto=wapp"  class="notranslate" translate="no"><b>EN</b></a> )</div -->

Automatically translated versions <span class="notranslate" translate="no">[**EN**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en-GB&_x_tr_pto=wapp), [**FR**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=fr&_x_tr_hl=fr-FR&_x_tr_pto=wapp), [**NL**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=nl&_x_tr_hl=nl-NL&_x_tr_pto=wapp), [**PL**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=pl&_x_tr_hl=pl-PL&_x_tr_pto=wapp), [**PT**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=pt&_x_tr_hl=pt-PT&_x_tr_pto=wapp), [**ES**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=es&_x_tr_hl=es-ES&_x_tr_pto=wapp), [**RU**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=ru&_x_tr_hl=ru-RU&_x_tr_pto=wapp), [**CS**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=cs&_x_tr_hl=cs-CS&_x_tr_pto=wapp), [**SK**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=sk&_x_tr_hl=sk-SK&_x_tr_pto=wapp), [**BG**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=bg&_x_tr_hl=bg-BG&_x_tr_pto=wapp), [**SR**](https://github-com.translate.goog/clage-gmbh/clage_modbus/wiki/clage_modbus.py?_x_tr_sl=auto&_x_tr_tl=sr&_x_tr_hl=sr-SR&_x_tr_pto=wapp)</span> *Do not click twice. There is not translation of the translation.*

***


# `clage_modbus.py`

-----------------

[Python](https://de.wikipedia.org/wiki/Python_(Programmiersprache)) [`pymodbus`](https://pymodbus.readthedocs.io/en/latest/) basiertes Werkzeug, um einen Durchlauferhitzer der CLAGE GmbH auf der Kommandozeile abzufragen, zu steuern und zu testen.

* [**`clage_modbus.py`**](https://github.com/clage-gmbh/clage_modbus/blob/main/src/clage_modbus.py)

## Voraussetzungen

Das Skript läuft unter Python Version 3 und benötigt ein Reihe von Modulen, die größtenteils zur Standardinstallation gehören sollten.
Sollte das im Einzelfall nicht der Fall sein, können diese Module entweder über der Softwareverwaltung des Betriebssystems oder mit
[`pip3`](https://www.activestate.com/resources/quick-reads/how-to-install-and-use-pip3/)
nachinstalliert werden. Benötigt werden u.a.:

`pymodbus datetime logging difflib argparse sys glob serial re dateutil time os ipaddress`

Zusätzlich werden die oben erwähnten [Lookup-Tabellen](https://de.wikipedia.org/wiki/Lookup-Tabelle) in ihrer Version für Python (als [`map`](https://www.w3schools.com/python/ref_func_map.asp)) benötigt:

* [`clage_modbus_mapping.py`](https://github.com/clage-gmbh/clage_modbus/tree/main/src/clage_modbus_mapping.py)
* [`clage_param.py`](https://github.com/clage-gmbh/clage_modbus/tree/main/src/clage_param.py)

## Inbetriebnahme

### Optionen und Module

Kommandozeilenoptionen können mit

`./clage_modbus.py -h`

angezeigt werden.
Falls das Betriebssystem nicht automatisch erkennt, dass die Datei ein ausführbares Python-Skript ist, kann man es auch explizit darauf hinweisen:

`python3 ./clage_modbus.py -h` bzw. `python clage_modbus.py -h`

Auf [POSIX](https://de.wikipedia.org/wiki/Portable_Operating_System_Interface) konformen Systemen genügt es in der Regel wenn Python v3 installiert ist und das Skript als Ausführbar markiert wurde.

`chmod 755 clage_modbus.py`.

Sollten Meldungen über fehlende Module erscheinen, müssen diese nachinstalliert werden (siehe [Installing Python Modules](https://docs.python.org/3/installing/index.html) und [\#Python\_Module](#Python_Module)) z.B. durch.

`pip3 install --upgrade -r [**requirements.txt**](https://github.com/clage-gmbh/clage_modbus/tree/main/src/requirements.txt)`

Eine vollständige Installation sieht auf POSIX Systemen folgendermaßen aus:

``` {.bash}
git clone https://github.com/clage-gmbh/clage_modbus.git 
cd clage_modbus/src
# Make python and shell executable
chmod 755 *.py *.sh
# Install requirements
pip3 install --upgrade -r requirements.txt
```

Danach ggf. noch die `PATH` Variable passend justieren.

### Modbus RTU

Für den Betrieb unter Modbus RTU benötigt das Skript auf dem System eine serielle Schnittstelle, die mit dem EIA-485 Bus des Durchlauferhitzers verbunden ist.
Dazu kann ein einfacher USB nach EIA-485 Adapter, möglichst mit Isolation verwendet werden:

* z.B. [WaveShare USB TO RS232 RS485 TTL Industrial Isolated Converter](https://eckstein-shop.de/WaveShareUSBTORS232RS485TTLIndustrialIsolatedConverter)

Beim Anschluss ist darauf zu achten, dass der EIA-485 Bus

1. an beiden Enden mit je einem [Abschlusswiderstand](https://de.wikipedia.org/wiki/Eingangswiderstand) versehen ist
2. die Leitung nirgends Abzweigungen enthält, sondern der Bus eine lineare [Topologie](https://de.wikipedia.org/wiki/Topologie_(Rechnernetz)) aufweist
3. ein Kabel mit dem passenden [Wellenwiderstand](https://de.wikipedia.org/wiki/Wellenwiderstand) verwendet wurde
4. ein [Kabel mit verdrillten Doppeladern](https://de.wikipedia.org/wiki/Twisted-Pair-Kabel) verwendet wurde
5. alle Geräte die mit dem Bus kommunizieren sollen mit diesem verbunden und geeignet Versorgt sind
6. an allen Geräten die Leitungen **A+** und **B-** mit der korrekten [Polarität](https://de.wikipedia.org/wiki/Polarität_(Physik)) angeschlossen wurden.

#### Sonderfall METZ Connect

METZ Connect verwendet hier die Bezeichnungen **A-** und **B+**.
Hier muss man sich an \'+\' und \'-\' orientieren, während die Buchstaben gegenüber den üblichen Angaben (z.B. aus Datenblättern der Halbleiterhersteller) vertauscht sind.
Man verbindet also

* METZ Connect **B+** mit **A+** anderer Hersteller und
* METZ Connect **A-** mit **B-** anderer Hersteller.

#### Serielle Schnittstelle (UART)

Das Skript verwendet die letzte auffindbare **serielle Schnittstelle**.
Auf POSIX Systemen ist das `/dev/ttyUSB`***`N`*** mit dem jeweils größten Wert für ***`N`***.
Auf Systemen von Microsoft ist das entsprechend `COM`***`N`***.
Diese als Voreinstellung ermittelte serielle Schnittstelle wird auch als default bei der Ausgabe von `-h` angezeigt.
Sollte man eine andere Schnittstelle verwenden, muss diese mit der Option `--uart` oder kurz `-u` vorgegeben werden.

#### Übertragungsparameter

Das Gleiche gilt, wenn man von der Voreinstellung abweichende Übertragungsparameter anwenden möchte:

* [Symbolrate](https://de.wikipedia.org/wiki/Symbolrate) bzw. Baudrate `-b`, `--baudrate`
* [Paritätsbit](https://de.wikipedia.org/wiki/Parit%C3%A4tsbit) `-p`, `--parity`
  * N (none) also **kein** Paritätsbit
  * O (odd) also **ungerade** oder
  * E (even) für eine Prüfung auf eine **gerade** Parität.

### Modbus TCP

Wenn der CLAGE Durchlauferhitzer mit einem Modbus verbunden ist an dem ein **Gateway** arbeitet, kann man ihn auch über Modbus TCP abfrage und steuern.
Dazu benötigt das Skript die IP-Adresse des Gateways und ggf. die eingestellte Nummer des Ports.

`./clage_modbus.py --ip_addr 192.168.5.160 --port 502 --server_id=97 --read temp_setpoint_C10`

Der Port ist bei vielen Geräten 502 und hier auch als Vorgabe eingestellt.
Man kann das Kommando also kürzen.

`./clage_modbus.py -i 192.168.5.160 -s97 -r temp_setpoint_C10`

### Umgebungsvariablen

Betriebssysteme erlauben es Voreinstellungen auch über [Umgebungsvariablen](https://de.wikipedia.org/wiki/Umgebungsvariable) (engl. [environment variables](https://en.wikipedia.org/wiki/Environment_variable)) zu konfigurieren.
`clage_modbus.py` unterstützt die folgenden Variablen:

* `CLAGE_MODBUS_SERVER_ID` Modbus Server ID des Durchlauferhitzers
* `CLAGE_MODBUS_IP_ADDR` TCP/IP Adresse des Gateways das mit dem Durchlauferhitzer über Modbus verbunden ist
* `CLAGE_MODBUS_IP_PORT` TCP Port des Gateways
* `CLAGE_MODBUS_UART` Name der seriellen Schnittstelle die für Modbus RTU genutzt werden soll
* `CLAGE_MODBUS_BAUDRATE` Baudrate die für die Übertragung auf der seriellen Schnittstelle genutzt werden soll
* `CLAGE_MODBUS_PARITY` [Paritätsbit](wpde:Paritätsbit "wikilink") für die Übertragung auf der seriellen Schnittstelle

Es gelten dabei folgende Prioritäten, wobei jede Stufe die Einstellungen
der vorherigen überschreibt:

* Manche Parameter haben ein feste Voreinstellung
* Manche Parameter können ggf. ermittelt werden (z.B. Suche nach letzter serieller Schnittstelle)
* Parameter die als Umgebungsvariable definiert sind
* Parameter die auf der Kommandozeile vorgegeben werden

Die Kommandozeile überschreibt also zum Schluss bei Bedarf alle anderen.
Ist auf diesem Weg eine IP-Adresse gesetzt, wird Modbus TCP verwendet.
Nur wenn auf keinem Weg eine IP-Adresse gesetzt wurde, aber eine serielle Schnittstelle bekannt ist wird Modbus RTU verwendet.

Wenn das Resultat nicht der Erwartung entspricht, sollte man sich die Ausgabe der Option `--verbose` kurz `-v` ansehen.
Auf POSIX konformen System kann man das Skript also z.B. fest auf die Verwendung eines vorgegebenen Gateways und einer Server ID einstellen, indem man die dafür vorgesehenen Umgebungsvariablen exportiert.

`export CLAGE_MODBUS_IP_ADDR=192.168.5.160`\
`export CLAGE_MODBUS_SERVER_ID=97`

Danach kann man die Wirkung der Vorgabe prüfen.

`./clage_modbus.py -v -r temp_setpoint_C10`

## Anwendung

Das Skript gibt eine Reihe typischer Beispielanwendungen aus, wenn es mit der Option `--examples` aufgerufen wird.

`./clage_modbus.py --server_id=0 --examples`

Die Angabe der Modbus Server ID is obligatorisch, da sonst nicht geklärt ist, welches Gerät am Bus gemeint ist.
Hier geben wir einfach die Adresse für [Broadcast](https://de.wikipedia.org/wiki/Broadcast) (0) an.

Die Durchlauferhitzer der CLAGE GmbH verwenden ab Werk die letzten zwei Ziffern ihrer Seriennummer als Modbus Server ID.
Sollten die Ziffern beide Null sein (`S/N xxxxx00`) wird 100 verwendet, da das Gerät ansonsten auf der Adresse für [Broadcast](https://de.wikipedia.org/wiki/Broadcast) arbeiten würde.

Die meisten Optionen haben eine lange, gut lesbare und ein kurze Schreibweise.

`./clage_modbus.py -s0 -x`

Die kurzen Optionen können auch zusammengefasst werden.

`./clage_modbus.py -xs0`

Eine Liste der verfügbaren Parameter kann mit der Option `--list` ausgegeben werden.

`./clage_modbus.py --server_id=0 --list`

kurz

`./clage_modbus.py -ls0`

### Parameter lesen

Der wichtigste Parameter eines Durchlauferhitzers ist die Temperatur, die er am Auslauf erzeugen soll.
Dieser Parameter hat den Namen `temp_setpoint_C10`.

* `temp` weist auf eine Temperatur hin
* `setpoint` weist auf einen Vorgabe (Sollwert) hin
* `C10` gibt an, dass der Wert in 10tel Grad Celsius übertragen wird.

Man kann die aktuelle Einstellung mit der Option `--read` lesen.

`./clage_modbus.py --server_id=97 --read=temp_setpoint_C10`

In dem Beispiel hat das Gerät eine Seriennummer die mit den Ziffern `9` und `7` endet.
Als Ausgabe erhält man

`480 = 48.0 °C : Outlet temperature setpoint [1/10 deg centigrade]`

Der Rohwert ist 480 und ergibt nach Anwendung der Einheit `C10` die Ausgangstemperatur von 48.0 °C.
Die kurze (weniger lesbare) Anwendung ist.

`./clage_modbus.py -s97 -r temp_setpoint_C10`

Man kann mehrere Parameter mit einem Kommando lesen.
Dazu kann man entweder der Option `-r` mehrere Parameternamen übergeben

`./clage_modbus.py -s97 -r temp_setpoint_C10 flow_max_lmin10`

oder man gibt die Option `-r` mehrfach an

`./clage_modbus.py -s97 -r temp_setpoint_C10 -r flow_max_lmin10`

Die Ausgabe ist eine Zeile pro Parameter

`480 = 48.0 °C : Outlet temperature setpoint [1/10 deg centigrade]`\
`100 = 10.0 l/min : Maximum volume per time at outlet [1/10 l/min]`

#### Formate

Je nach Anwendung kann die Ausgabe mit der Option `--format` kurz `-f` angepasst werden.
Zur Verfügung stehen:

* `default` kurz `d`: Ausgabe in einer für Menschen verständlichen Form. Diese Ausgabe ist nicht geeignet, wenn sie wieder von einer Maschine gelesen werden soll.
* `csv` kurz `c`: Ausführliche tabellarische [CSV](https://de.wikipedia.org/wiki/CSV_(Dateiformat)) Ausgabe.
* `raw` kurz `r`: Tabellarische [CSV](https://de.wikipedia.org/wiki/CSV_(Dateiformat)) Ausgabe der rohen Werte.

Man kann z.B. alle Parameter eines Geräts in eine CSV-Datei speichern.

`./clage_modbus.py --server_id=97 --read list --format csv >parameter.csv`

Will man eine Ausgabe später in einen zeitlichen Zusammenhang mit einer anderen Ausgabe stellen, ist es hilfreich wenn beide Tabellen eine einheitliche chronologisch sortierbare Zeitmarke haben.
Die Option `--timestamp` kurz `-t` erlaubt dazu drei Einstellungen:

* `no`: Der Ausgabe wird keine Zeitmarke vorangestellt. Das die Voreinstellung.

* `iso`: Der Ausgabe wird eine UTC Zeitmarke nach [ISO 8601](https://de.wikipedia.org/wiki/ISO_8601) vorangestellt.
Dieses Format ist so aufgebaut, dass eine [lexikalische Sortierung](https://de.wikipedia.org/wiki/Lexikographische_Ordnung) gleichzeitig auch einer [chronologieschen](https://de.wikipedia.org/wiki/Chronologie) Ordnung entspricht.
Damit können mehrere Dateien mit entsprechenden Ausgaben durch einfaches aneinanderfügen und anschließendes Sortieren in eine gemeinsame Zeitreihe überführt werden.

  `cat einzeltabelle*.csv | sort >gemeinsam.csv`

* `epoch`: Der Ausgabe wird die [Unixzeit](https://de.wikipedia.org/wiki/Unixzeit) seit der [UNIX-Epoche](https://de.wikipedia.org/wiki/Epoche_(Chronologie)#Uhrzeitgenaue_Epochen) als Ganzzahl in Sekunden vorangestellt.
Damit lassen sich Tabellen durch numerische Sortierung chronologisch ordnen.
Die Darstellung ist kompakter aber nicht mehr für Menschen lesbar.

  `cat einzeltabelle*.csv | sort -n -t ',' -k 1 >gemeinsam.csv`

Will man z.B. für die Prüfung der [EMV Störfestigkeit](https://de.wikipedia.org/wiki/Störfestigkeit_(EMV)) eine Regelmäßige Temperaturverstellung für die spätere Auswertung protokollieren, kann man eine Sequenz (siehe [\#Sequenzen](#Sequenzen "wikilink")) mit Zeitmarken in eine Datei schreiben.

`./clage_modbus.py -s97 -a t=temp_setpoint_C10 -cR t=45 t w:1s t=32 t w:1s -f r -t iso >protokoll.csv`

Das entspricht in ausführlicher Schreibweise

`./clage_modbus.py --server_id=97 --alias temp=temp_setpoint_C10 --cycle --run temp=45 temp wait:1s temp=32 temp wait:1s --format raw --timestamp iso >protokoll.csv`

### Fehlersuche

Treten bei der Abfrage von Parametern Fehler auf, kann man verschiedene Möglichkeiten zur Diagnose nutzen.
Die Option `--verbose` kurz `-v` zeigt zusätzliche Ausgaben an.
Will man ein Gerät testen, kann man als einzigen zu lesenden Parameter `list` oder kurz `l` angeben.
Damit werden alle mit `--list` angezeigten und in den Lookup-Tabelle bekannten Parameter abgefragt.

`./clage_modbus.py -s97 --read list --verbose`

Es ist allerdings normal, dass einige Parameter nicht gelesen werden können und entsprechende Meldung erfolgt.
Es existieren Parameter die ihrem Konzept nach nur zum Schreiben vorgesehen sind, oder nur nachdem sie geschrieben wurden wieder ausgelesen werden können.
Beispiel:

`read modbus_epoch_s[0]: Exception Response(131, 3, IllegalAddress)`

Mit `modbus_epoch_s` kann man bei Bedarf die Systemzeit des Geräts über den Modbus stellen, um auch ohne SNTP z.B. die Erfassung der Statistik zu aktivieren.

Will man im Fehlerfall den Vorgang genau betrachten, kann man mit der Option `--log` die Ausgabe des Loggings der Module in `pymodbus` aktivieren.

`./clage_modbus.py -s97 --read modbus_epoch_s --verbose --log`

Man erhält eine sehr ausführliche Ausgabe, der man z.B. auch die genaue Antwort, in diesem Fall die Fehlermeldung wegen des nicht lesbaren Parameters entnehmen kann.

`Read: ['modbus_epoch_s']`\
`2023-08-17 09:01:23,139 DEBUG    transaction    :110      Current transaction state - IDLE`\
`2023-08-17 09:01:23,139 DEBUG    transaction    :115      Running transaction 1`\
`2023-08-17 09:01:23,139 DEBUG    transaction    :206      SEND: 0x61 0x3 0x1 0x9a 0x0 0x4 0x6c 0x7a`\
`2023-08-17 09:01:23,139 DEBUG    sync           :75       New Transaction state 'SENDING'`\
`2023-08-17 09:01:23,139 DEBUG    transaction    :209      Changing transaction state from 'SENDING' to 'WAITING FOR REPLY'`\
`2023-08-17 09:01:23,209 DEBUG    transaction    :284      Changing transaction state from 'WAITING FOR REPLY' to 'PROCESSING REPLY'`\
`2023-08-17 09:01:23,209 DEBUG    transaction    :214      RECV: 0x61 0x83 0x2 0xc0 0xef`\
`2023-08-17 09:01:23,209 DEBUG    rtu_framer     :175      Getting Frame - 0x83 0x2`\
`2023-08-17 09:01:23,209 DEBUG    factory        :246      Factory Response[131]`\
`2023-08-17 09:01:23,210 DEBUG    rtu_framer     :110      Frame advanced, resetting header!!`\
`2023-08-17 09:01:23,210 DEBUG    transaction    :418      Adding transaction 1`\
`2023-08-17 09:01:23,210 DEBUG    transaction    :180      Changing transaction state from 'PROCESSING REPLY' to 'TRANSACTION_COMPLETE'`\
`read modbus_epoch_s[0]: Exception Response(131, 3, IllegalAddress)`

### Parameter schreiben

Die Temperaturvorgabe des Durchlauferhitzers lässt sich einstellen und hat einen Wertebereich, ist also kein einfacher Schalter ([bool](https://de.wikipedia.org/wiki/Boolesche_Funktion)).
Derartige Werte werden als

* *analog Ausgang*,
* *AOUT* oder
* *Ausgangs Halteregister*

bezeichnet.
Die genaue Zuordnung auf das Register und den Registertyp erledigt das
Skript mit den bereits erwähnten [Lookup-Tabellen](https://de.wikipedia.org/wiki/Lookup-Tabelle).
Dabei sind jedem Parameter Attribute zugeordnet:

* Datentyp: `u16`, `i32`, \...
* Einheit: `10lmin`, `10C`, \...
* Modbus Art des Registers: `ain`, `din`, `aout`, `dout` (lesbar,
    schreib und lesbar, Schalter (boolean), Stellgröße (analog))
* Modbus Adresse des Registers

Anhand dieser Angaben ermittelt das Skript wie der betreffende
Parameters übertragen wird, umzurechnen ist und ob er auf mehrere
Register verteilt ist.

Man kann von einem Parameter seinen rohen Registerwert mit \':\'
schreiben

:   `./clage_modbus.py -s97 -w temp_setpoint_C10:355`

das entspricht dann einer Temperaturvorgabe von 35.5 °C. Bei Parametern
mit unterstützter Umrechnung kann auch der Wert in seiner lesbareren
Form mit \'=\' eingegeben werden

:   `./clage_modbus.py -s97 -w temp_setpoint_C10=35.5`

Wie bei `-r` kann auch `-w` mehrfach oder mit mehreren Parametern
verwendet werden.

:   `./clage_modbus.py -s97 -w temp_setpoint_C10=35.5 -w flow_max_lmin10=9.5`

Auch Lesen und Schreiben lässt sich kombiniert ausführen. Dabei werden
immer zuerst die Leseoperationen und danach die Schreibzugriffe
ausgeführt. Man kann also die Temperaturvorgabe auslesen und danach
verändern.

:   `./clage_modbus.py -s97 -r temp_setpoint_C10 -w temp_setpoint_C10=35.5`

Zur vereinfachten Steuerung des Geräts in der im Gerät vorgegebenen Schrittweite,
kann man auch die Gewünschte Anzahl Veränderungen angeben. Die *einmalige* Betätigung
der Taste '+' entspricht damit

:   `./clage_modbus.py -s97 -w temp_setpoint_delta_steps:1`

entsprechen wäre die *dreimalige* Betätigung der Taste '-'

:   `./clage_modbus.py -s97 -w temp_setpoint_delta_steps:-3`

Genauso kann man auch die Begrenzung des Durchfluss z.B. 2 Stufen erhöhen.

:    `./clage_modbus.py -s97 -w flow_max_delta_steps:2`

*Vorsicht*: Die Stufen entsprechen bei Temperaturen zwischen 35°C und 43°C einer Schrittweite von 0.5 K. Ebenso wird die Begrenzung des Durchfluss von 4.5 l/min bis 10 l/min in Schritten von 0.5 l/min durchgeführt. Oberhalb von 14 l/min `Automatik` und `Max`.

Die Register für Veränderung in Stufen (`*_delta_steps`) sind für die einfachere Integration externen Bedienelemente über den Modbus vorgesehen.

### Sequenzen

Für einfache Prüfläufe, können Schreib- und Lesezugriffe auch in einer
Reihenfolge als Sequenz ausgeführt werden. Das Lesen und anschließende
Veränder der Temperaturvorgabe ist damit auch so möglich.

:   `./clage_modbus.py -s97 -R temp_setpoint_C10 temp_setpoint_C10=45.5`

Die Option `-R` oder lang `--run` liest eine Folge von Aktionen die aus

* Lesezugriffen bestehen wenn nur der Parametername gegeben ist (z.B. `temp_setpoint_C10`)
* Schreibzugriffe in ihrer
  * rohen Form `<Parametername>`{=html}`:``<Ganzzahl>`{=html} (z.B. `temp_setpoint_C10:365`)
  * oder als Ausdruck `<Parametername>`{=html}`=``<Ausdruck>`{=html} (z.B. `temp_setpoint_C10=36.5`)
* Wartezeiten in Sekunden `wait:``<Zahl>`{=html}`<Einheit>`{=html} (z.B. `wait:1s`)

Zusammen mit der Option `--cycle` oder kurz `-c` kann man damit den Stimulus für einfache Tests erzeugen.
Will man z.B. auf dem Modbus regelmäßigen Datenverkehr den man am Display erkennen kann, so kann man zyklisch die Temperatur verändern.

`./clage_modbus.py -s97 -cR temp_setpoint_C10=45.5 wait:1s temp_setpoint_C10=35 wait:1s`

Will man jetzt jeweils noch den Wert zurück lesen um auch auf diesem Weg die Übertragung zu prüfen, kann man in die Sequenz Lesezugriffe einfügen.

`./clage_modbus.py -s97 -cR temp_setpoint_C10=45.5 temp_setpoint_C10 wait:1s temp_setpoint_C10=35 temp_setpoint_C10 wait:1s`

Man erhält

`455 = 45.5 °C : Outlet temperature setpoint [1/10 deg centigrade]`\
`350 = 35.0 °C : Outlet temperature setpoint [1/10 deg centigrade]`\
`455 = 45.5 °C : Outlet temperature setpoint [1/10 deg centigrade]`\
`350 = 35.0 °C : Outlet temperature setpoint [1/10 deg centigrade]`\
`455 = 45.5 °C : Outlet temperature setpoint [1/10 deg centigrade]`

bis das Skript mit Ctrl-C abgebrochen wird.

Hinter `wait:` können Zeiten mit Einheiten verwendet werden:

* `ms` Millisekunden
* `s` Sekunden
* `min` Minuten
* `h` Stunde
* `d` Tage
* `w` Wochen

Zusätzlich kann die Zeit eine Gleitkommazahl sein.
Einen schnelleren Ablauf bekommt als also mit

`./clage_modbus.py -s97 -cR temp_setpoint_C10=45.5 temp_setpoint_C10 wait:250ms temp_setpoint_C10=35 temp_setpoint_C10 wait:250ms`

oder gleichbedeutend auch

`./clage_modbus.py -s97 -cR temp_setpoint_C10=45.5 temp_setpoint_C10 wait:.25s temp_setpoint_C10=35 temp_setpoint_C10 wait:.25s`

Da diese Sequenzen in der Regel öfters den gleichen Parameter verwenden und die Parameternamen sprechend also eher lang sind, kann man sie auf der Zeile kürzen, indem man mit der Option `--alias` kurz `-a` eine Abkürzung vorgibt.
Zusätzlich darf man `wait` auch ohne Alias mit `w` abkürzen.
Das Beispiel oben kann also auch so geschrieben werden.

`./clage_modbus.py -s97 -a t=temp_setpoint_C10 -cR t=45.5 t w:.25s t=35 t w:.25s`

Diese Schreibweise ist zwar kompakter, wirkt aber in dieser Form auch schon eher kryptisch.

Für komplexere Abläufe, kann man die in `clage_modbus.py` definierte Klasse `clage_modbus` auch in eigenen Python Skripten einbinden.

### Initiale Einstellung der Maximalleistung
Bei der erstmaligen Inbetriebnahme oder nach einem Rücksetzten auf Werkseinstellung (Jumper am Leistungsteil) muss die maximale Leistung für den weiteren Betrieb eingestellt werden.
Im Folgenden finden Sie ein Beispiel mit einem RS485 Adapter an `ttyUSB0` und einem Durchlauferhitzer mit der Modbus Server ID `97`.

Kommunikationsparameter festlegen und maximale Leistung abfragen:
```text
$ export CLAGE_MODBUS_UART=/dev/ttyUSB0
$ export CLAGE_MODBUS_BAUDRATE=19200
$ export CLAGE_MODBUS_PARITY=N
$ export CLAGE_MODBUS_SERVER_ID=97
$ ./clage_modbus.py -r power_max_kW10
read of power_max_kW10[0] failed: Exception Response(132, 4, IllegalAddress)
finish
```
Die Anfrage resultiert in einer Fehlermeldung `IllegalAddress` weil ohne eine Einstellung der maximalen Leistung dieser Wert nicht gelesen werden kann.

Abfrage der MPS Stufe:
```text
$ ./clage_modbus.py -r mps_id
1 = 1 u8mpsid : MPS level to be initially selected (0 to mps_id_end-1)
finis
```
Die Vorgabe der Stufe ist 1 (default).

Abfrage der Anzahl unterstützter MPS Stufen:
```text
$ ./clage_modbus.py -r mps_id_end
4 = 4 u8mpsid : Number of MPS levels supported
finish
```
Dieses Gerät unterstützt 4 verschiedene MPS Stufen die als [0...3] eingestellt werden können.

Abfrage der elektrischen Maximalleistung jeder Stufe:
```text
$ ./clage_modbus.py -r mps0_kW10 mps1_kW10 mps2_kW10 mps3_kW10
180 = 18.0 kW : Maximum power at MPS level 0
210 = 21.0 kW : Maximum power at MPS level 1
240 = 24.0 kW : Maximum power at MPS level 2
270 = 27.0 kW : Maximum power at MPS level 3
finish
```
Dieses Gerät unterstützt Maximalleistungen von 18 kW (0) bis 27 kW (3).

Wir geben eine maximale Leistung von 24 kW (2) vor:
```text
$ ./clage_modbus.py -w mps_id:2
finish
```
Das Gerät übernimmt die ausgewählte Stufe 24 kW (2) als zu verwendende Maximalleistung.

Jetzt sollte die Abfrage von oben statt mit einem Fehler mit dem nun bekannten Wert beantwortet werden:
```text
$ ./clage_modbus.py -r power_max_kW10
240 = 24.0 kW : Maximum power consumption [1/10 kW] (MPS selected)
finish
```
Das Bestätigt die korrekte Übernahme der gewünschten Maximalleistung.

### Python Sequenzen

Da es wenig Sinn macht in einer [Skriptsprache](wpde:Skriptsprache "wikilink") wie [Python](wpde:Python_(Programmiersprache) "wikilink") wieder ein Skriptsprache zu [implementieren](wpde:Implementierung#Softwaretechnik "wikilink"), sind keine komplexeren Vorgänge als konstante zyklische Sequenzen direkt auf der Kommandozeile vorgesehen.
Wer komplexere Vorgänge implementieren möchte, der kann sehr einfach die Klassen `clage_modbus` in einem eigenen Python Skript verwenden.
Das soll hier am Beispiel einer Temperaturrampe gezeigt werden.

``` {.python}
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
#
# Example how to use clage_modbus class for more complex sequences.
#
import clage_modbus

# Create an object of class clage_modbus from module of the same name.
c = clage_modbus.clage_modbus()
# Read command line arguments
c.check_args()
# Connect to server with ID taken from command line
c.connect()
# Valid interval
minmax = (20.0, 60.0)
# Start temperature
temp = minmax[0]
# Increase
while True:
    c.set_any(f'temp_setpoint_C10={temp}')
    c.do_step(f'wait:500ms')
    temp = temp+1.0 if temp+1.0 <= minmax[1] else minmax[0]

# EOF
```

Dieses Beispiel übernimmt alle nicht zu verändernden Funktionen des oben beschriebenen Werkzeugs für die Kommandozeile, lädt die Datei aber nicht als auszuführendes Skript sondern als Modul.
Dadurch wird die Funktion `main()` des Werkzeugs nicht aufgerufen.
Stattdessen kann man die Vorgänge im eigenen Skript selbst steuern, aber mit allem Komfort der darunter liegenden Klasse des ursprünglichen Werkzeugs.

### Shell Sequenzen

Das Python Skript lässt sich natürlich auch aus jedem anderen Skript heraus verwenden.
Das Beispiel der Temperaturrampe lässt sich z.B. auch als Shell-Skript erstellen.

``` {.bash}
#!/bin/bash
#
# Temperature ramp by TCP-Modbus gateway
#

# Config gateway to use
export CLAGE_MODBUS_IP_ADDR=192.168.5.160
# Config server ID of CLAGE device
export CLAGE_MODBUS_SERVER_ID=97
# Config name of parameter
PARAM=temp_setpoint_C10

trap "echo 'Ramp stopped'; exit" SIGINT

while true
do
    for temp in {20..60}
    do
        ./clage_modbus.py -R ${PARAM}=${temp} wait:1s ${PARAM}
    done
done

#EOF
```

### Modbus GUI

Wer eine richtige interaktive GUI mit einem Modbus Klienten erstellen möchte, der sollte das nicht mit einem synchronen Modbus Klienten wie `pymodbus.client.sync` machen, da die GUI ansonsten während der Abfragen blockiert.
Dafür ist die Klasse `clage_modbus` eigentlich nicht entwickelt worden.
Wer aber einfach nur ein paar simple Anzeigen und Aktionen mit einem graphischen Frontend versehen möchte, der kann das indem er `tk` zusammen mit `clage_modbus` verwendet.

``` {.python}
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
#
# Example how to use clage_modbus class for a GUI.
#
import clage_modbus
import tkinter as tk

param_name = 'temp_setpoint_C10'


def update_temp():
    # Ask for new value and convert to base unit.
    base = c.get_base_value(param_name, c.get_value(param_name))
    # Write value and unit to string that is displayed by label.
    temp_str.set(f'{base} {param_unit}')
    # Next update in a second.
    window.after(1000, update_temp)


# Create an object of class clage_modbus from module of the same name.
c = clage_modbus.clage_modbus()
# Read command line arguments
c.check_args()
# Connect to server with ID taken from command line
c.connect()
param_unit = c.get_base_unit(param_name)

# Create a window (not a windows save us from that)
window = tk.Tk()
window.title("CLAGE")
# Nice frame around.
frame = tk.LabelFrame(window, text="Setpoint", padx=10, pady=10)
# Create a TK string variable
temp_str = tk.StringVar()
temp_str.set('--')
# Create a label inside the window showing that string
label = tk.Label(frame, textvariable=temp_str,
                 font=("Helvetica", 24), fg="blue")
label.pack()
frame.pack()
# Let the temperature update in a second.
window.after(500, update_temp)
# Operate the GUI main loop
if c.args.verbose:
    print('start main loop of GUI')
window.mainloop()

# EOF
```

Dieses Beispiel öffnet ein Fenster.
Fügt in das Fenster einen Rahmen für ein Label ein.
Fügt in den Rahmen ein Label mit einer zu zeigenden Variablen ein.
Danach wird alles angezeigt und die Arbeitsschleife der GUI betrieben.
Mit `after()` wird dafür gesorgt, dass ein Objekt der Klasse `clage_modbus` einmal pro Sekunde nach der aktuellen Temperatureinstellung gefragt wird.
Aus diesem Wert, wird die String-Variable des Labels aktualisiert.
Das Beispiel übernimmt ansonsten die Eigenschaften von `clage_modbus.py` und wird genauso mit Angabe der Server ID gestartet.

`./clage_modbus_gui.py -s97`

Mit dieser Methode kann man sich relativ einfach ein eigenes Widget zur Anzeige eines zu [pollenden](wpde:Polling_(Informatik) "wikilink") Parameters erstellen.
Erstellt man mehrere dieser Widgets für verschiedene Parameter in einem Grid-Layout, erhält man eine kontinuierliche Anzeige der Werte.

``` {.python}
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
#
# Example how to use clage_modbus class for a GUI.
#
import clage_modbus
import tkinter as tk


class param_widget(tk.LabelFrame):
    '''Frame with a label inside showing a parameter'''

    def __init__(self, parent, param_name, frame_text):
        # Setup the frame we inherit
        tk.LabelFrame.__init__(self, parent, text=frame_text, padx=10, pady=10)
        # Keep parameter name and unit for update()
        self.param_name = param_name
        self.param_unit = c.get_base_unit(self.param_name)
        # Create a TK string as dynamic content of the label.
        self.str = tk.StringVar()
        self.str.set('--')
        # Create a label as child of this frame showing the TK string.
        self.label = tk.Label(self, textvariable=self.str,
                              font=("Helvetica", 24), fg="blue")
        # Inside the frame we use pack() for layout (outside grid())
        self.label.pack()
        # Let the first update happen in 0.5 seconds
        self.master.after(500, self.update)

    def update(self):
        # Ask for new value and convert to base unit.
        base = c.get_base_value(self.param_name, c.get_value(self.param_name))
        # Write value and unit to string that is displayed by label.
        self.str.set(f'{base} {self.param_unit}')
        # Next update in a second.
        self.master.after(1000, self.update)


# Create an object of class clage_modbus from module of the same name.
c = clage_modbus.clage_modbus()
# Read command line arguments
c.check_args()
# Connect to server with ID taken from command line
c.connect()

# Create a window (not a windows save us from that)
window = tk.Tk()
window.title("CLAGE")
for i in range(3):
    window.rowconfigure(i, weight=1)
for i in range(2):
    window.columnconfigure(i, weight=1)

# Create widget showing parameters as a sticky grid (table like)
setpoint = param_widget(window, 'temp_setpoint_C10', 'Setpoint')
setpoint.grid(row=0, column=0, sticky="nsew")
flow_max = param_widget(window, 'flow_max_lmin10', 'Flow Limit')
flow_max.grid(row=0, column=1, sticky="nsew")
temp_in = param_widget(window, 'temp_in_C10', 'Inlet Temp.')
temp_in.grid(row=1, column=0, sticky="nsew")
temp_out = param_widget(window, 'temp_out_C10', 'Outlet Temp.')
temp_out.grid(row=1, column=1, sticky="nsew")
flow = param_widget(window, 'flow_lmin10', 'Water Flow')
flow.grid(row=2, column=0, sticky="nsew")
power = param_widget(window, 'power_kW10', 'Power')
power.grid(row=2, column=1, sticky="nsew")

# Operate the GUI main loop
if c.args.verbose:
    print('start main loop of GUI')
window.mainloop()

# EOF
```

## Changelog

* **v0.1.6**: Added check for CLAGE magic at AIN\[400\] and check for
    register mapping version AIN\[401\].AIN\[402\].

## Tipps und Tricks

### Python Module

Einige Module haben in den Archiven nicht exakt den Namen mit dem sie importiert werden.
So kann z.B. das Modul `dateutil` auch unter `python-dateutil` vorliegen.
Besonders in den Systemeigenen Paketverwaltungen wird oft auch die Skriptsprache und sogar deren Version vor den Namen gestellt, um sie von gleichnamigen Modulen anderen Sprachen oder Versionen zu unterscheiden.
Will man z.B. `dateutil` für Python Version 3 unter Ubuntu 22.04.3 LTS nicht mit `pip3` sondern mit der Systemeigenen Paketverwaltung installieren, geht das so.

`sudo apt-get install python3-dateutil`

Ohne dieses Präfix wären weit verbreitete Funktionsbibliotheken wie z.B. `yaml` nicht identifizierbar, da es z.B. auch `node-js-yaml` als Paket gibt.
Die Paketverwaltungen habe aber alle Funktionen, die einem dabei helfen den richtigen Namen für den benötigten Fall zu finden.

`apt-cache search dateutil`

Einige Module haben aber aufgrund bereits belegter Namen auch innerhalb von Pip Installs Packages (PIP) vom importierten Namen abweichende
Namen. In dem von `pip3` verwendeten Archiv [PyPI](https://pypi.org) (*Python Package Index*) gibt es dafür auch eine Suchfunktion z.B.
[search dateutil](https://pypi.org/search/?q=dateutil).
Hier kann man dann auch sehen, woher die verschiedenen Namen kommen.
Die selbe Funktionalität wird oft von verschiedenen Entwicklern mehrfach geschrieben.
Probleme mit Python Modulen, rühren also oft daher, dass versehentlich nicht nur die falsche Version sondern ggf. sogar die falsche Variante installiert wurde.

Liegt für ein Skript oder eine Gruppe von Skripten wie hier eine Datei [**`requirements.txt`**](../blob/main/src/requirements.txt)
vor, kann diese dazu verwendet werden, genau die ursprünglich bei der Entwicklung verwendeten Versionen und Varianten zu installieren.

`pip3 install -r requirements.txt`

[**`requirements.txt`**](../blob/main/src/requirements.txt) kann mit `pipreqs .` im Projektverzeichnis erzeugt werden.
