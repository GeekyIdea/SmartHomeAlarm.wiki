![](https://raw.githubusercontent.com/GeekyIdea/SmartHomeAlarm/master/img/Parametri%20MQTT.jpg)

In questa schermata è possibile modificare i parametri del protocollo [MQTT](https://it.wikipedia.org/wiki/MQTT)

**Abilita MQTT** Spuntando questa opzione è possibile abilitare il protocollo MQTT

**TLS** Spuntando questa opzione è possibile abilitare il protocollo TLS per avere una connessione sicura tra l'allarme e il broker MQTT.

| Command | Description |
| --- | --- |
| `Host` | L'url o l'indirizzo IP del broker MQTT |
| `Porta` | La porta utilizzata dal broker MQTT (0-65535)  (Default: **1883**)|
| `Client` | Il nome che identifica ogni client MQTT che si connette a un broker MQTT. Questo ID deve essere univoco per **ogni** dispositivo connesso al broker MQTT. |
| `User` | L'username necessaria per collegarsi al broker MQTT |
| `Password` | La password necessaria per collegarsi al broker MQTT |
| `Topic` | Il nome del topic che verrà utilizzato da questo dispitivio, è usato nei comandi e nelle risposte MQTT e **dovrebbe** essere unico |
| `Periodo Telemetria` | Il tempo in secondi passato il quale la centralina invia lo stato generale dell'allarme al broker MQTT  (Default: **300**)|

# Comandi via MQTT
Per inviare comandi e visualizzare le risposte avrai bisogno di un client [MQTT](https://mosquitto.org/).

I comandi MQTT vengono inviati alla centralina usando il seguente schema `cmd/%topic%/<COMANDO> <PARAMETRO>`

### Flusso dei comandi
Il seguente esempio approfondirà cosa succede quando si invia un comando MQTT.

* Chiedere alla centralina lo stato generale del sistema:
  ```java
  cmnd/topic-allarme/STATE ← 
     ↳ stats/topic-allarme/RESULT → {"Time":"23:0:46D19-4-2019","Uptime":"0D0:6:21","Status":"TOT","Wifi":{"SSId":"LA_MIA_RETE","RSSI":100,"Mac":"00:11:22:33:44:55"}}
  ```
In questo esempio possiamo vedere che è attivo l'allarme **Totale**

### Esempi
Nei seguenti esempi il nome del topic usato è **topic-allarme**

* **Attivare allarme totale** Contattare il topic `cmd/topic-allarme/STATE` ed inviare il seguente parametro `{"Status":"TOT"}`