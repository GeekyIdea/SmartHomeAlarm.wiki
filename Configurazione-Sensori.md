# Configurazione Sensori
![](https://github.com/GeekyIdea/SmartHomeAlarm/blob/master/img/Abilitazione%20Sensori.jpg)

In questa schermata è possibile abilitare o disabilitare i sensori collegati al Wemos.
I pin disponibili per il collegamento dei sensori vanno da **D0** a **D6**, l'uscita D7 è destinata **esclusivamente** all'attivazione o la disattivazione dell'allarme tramite Telecomando, mentre l'uscita D8 è destinata al relè della sirena.

I pin dei sensori ammettono tre valori: Nessuno, High, Low.

1. **Nessuno**: nessun sensore è collegato al pin. 
2. **High**: il sensore in caso di allarme **eroga** una tensione pari a 3.3V sul pin a cui è collegato.
3. **Low**: il sensore in caso di allarme **interrompe** una tensione pari a 3.3V sul pin a cui è collegato.

# Esempi di collegamento
