# Upload file .bin
Questo metodo consente di eseguire il flashing del file .bin direttamente sul dispositivo. Avrai bisogno dell'ultima versione dello strumento [esptool.py](https://github.com/espressif/esptool/archive/master.zip), di [Python 3.10.0 o superiore](https://www.python.org/ftp/python/3.10.0/python-3.10.0-amd64.exe) e dei [driver CH340](https://github.com/GeekyIdea/SmartHomeAlarm/raw/master/bin/ch341ser_win_3.5.zip)

1. Scarica l'ultimo bin di SmartHomeAlarm [disponibile](https://github.com/GeekyIdea/SmartHomeAlarm) 
2. Scarica l'ultima versione di [esptool.py](https://github.com/espressif/esptool/archive/master.zip)
3. Collega il Wemos al pc ed installa i seguenti [driver](https://github.com/GeekyIdea/SmartHomeAlarm/raw/master/bin/ch341ser_win_3.5.zip)
4. Installa [Python](https://www.python.org/ftp/python/3.10.0/python-3.10.0-amd64.exe)
5. Individua la porta COM assegnata al Wemos (negli esempi utilizzeremo la porta COM3)

# Esptool
1. Estrai l'archivio di esptool appena scaricato sul pc (per esempio in **C:\esptool**)
2. Copia il .bin dell'allarme nella cartella **C:\esptool** e rinominalo in **allarme.bin**
3. Apri il prompt dei comandi di Windows e digita
```
pip install pyserial
```
4. Digita il comando
```
cd C:\esptool
```
5. Digita il comando
```
esptool.py --port COM3 erase_flash
```
6. Digita il comando
```
esptool.py --port COM3 --baud 115200 write_flash -fm dio -fs 4MB 0x00000 "C:\esptool\allarme.bin"
```

# NodeMCU Flasher
In alternativa al metodo elencato in precedenza puoi fare l'upload del bin con NodeMCU Falsher.

1. Scarica l'ultimo bin di SmartHomeAlarm [disponibile](https://github.com/GeekyIdea/SmartHomeAlarm) 
1. Scarica l'ultima versione disponibile di [NodeMCU Flasher](https://github.com/nodemcu/nodemcu-flasher/blob/master/Win64/Release/ESP8266Flasher.exe)
3. Collega il Wemos al pc ed installa i seguenti [driver](https://github.com/GeekyIdea/SmartHomeAlarm/raw/master/bin/ch341ser_win_3.5.zip)
4. Individua la porta COM assegnata al Wemos (negli esempi utilizzeremo la porta COM3)
5. Dalla pagina _Operation_ di NodeMCU Flasher selezionare la porta COM3
![](https://github.com/GeekyIdea/SmartHomeAlarm/blob/master/img/Selezione%20Porta%20Com.jpg)
6. Dalla pagina _Config_ cliccare sulla chiave inglese presente nella prima riga e selezionare il file SmartHomeAlarm.bin
![](https://github.com/GeekyIdea/SmartHomeAlarm/blob/master/img/Selezione%20Bin.jpg)
7. Ritorna alla pagina _Operation_ e clicca sul tasto _Flash(F)_. Al termine della procedura, che durerà alcuni minuti, se tutto è andato per il meglio vi ritroverete una spunta verde, in basso sulla sinistra.
![](https://github.com/GeekyIdea/SmartHomeAlarm/blob/master/img/Flash%20Effettuato.jpg)
