# Abilitazione Sensori
![](https://raw.githubusercontent.com/GeekyIdea/SmartHomeAlarm/master/img/Abilitazione%20Sensori.jpg)

In questa schermata è possibile abilitare o disabilitare i sensori collegati al Wemos.
I pin disponibili per il collegamento dei sensori vanno da **D0** a **D6**, l'uscita D7 è destinata **esclusivamente** all'attivazione o la disattivazione dell'allarme tramite Telecomando, mentre l'uscita D8 è destinata al relè della sirena.

**Tips:** Quando si attivano i pin (settandoli in High o Low) la stringa alfanumerica (Dx) posta di lato al nome sensore diventerà verde, in questo modo è possibile riconoscere con facilità lo stato dei pin in base ai colori (Verde = attivato, Rosso = disattivato).

I pin dei sensori (da **D0** a **D6**) ammettono tre valori: Nessuno, High, Low.

1. **Nessuno**: nessun sensore è collegato al pin. 
2. **High**: il sensore in caso di allarme **eroga** una tensione pari a 3.3V sul pin a cui è collegato.
3. **Low**: il sensore in caso di allarme **interrompe** una tensione pari a 3.3V sul pin a cui è collegato.

Il pin D7 viene utilizzato per attivare l'allarme tramite telecomando o pulsante e segue le stesse regole dei sensori citati in alto.

Il pin D8 è settato in modalità **OUTPUT** ed ammette tre valori: Nessuno, High, Low.
1. **Nessuno**: nessun relè è collegato al pin. 
2. **High**: in caso di allarme il pin **eroga** una tensione pari a 3.3V al modulo relè sul quale è collegato la sirena.
3. **Low**: in caso di allarme il pin **interrompe** una tensione pari a 3.3V al modulo relè sul quale è collegato la sirena.

# Esempi di collegamento
Configurazione con sensore **Pir HC-501**:
![](https://raw.githubusercontent.com/GeekyIdea/SmartHomeAlarm/master/img/Esempio%20Pir.jpg)

Configurazione con **sensore magnetico** porte:
![](https://raw.githubusercontent.com/GeekyIdea/SmartHomeAlarm/master/img/Esempio%20Interruttore.jpg)

Configurazione con **sirena esterna**:
![](https://raw.githubusercontent.com/GeekyIdea/SmartHomeAlarm/master/img/Esempio%20Sirena.jpg)

Configurazione **tipica**:
![](https://raw.githubusercontent.com/GeekyIdea/SmartHomeAlarm/master/img/Esempio%20Completo.jpg)

# Configurazione Sensori
![](https://raw.githubusercontent.com/GeekyIdea/SmartHomeAlarm/master/img/Configurazione%20Sensori.jpg)

In questa schermata è possibile modificare il nome del sensore ed assegnare il sensore ad una o più specifiche zone dell'allarme.