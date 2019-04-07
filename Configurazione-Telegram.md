# Parametri Telegram
![](https://raw.githubusercontent.com/GeekyIdea/SmartHomeAlarm/master/img/Parametri%20Telegram.jpg)

In questa schermata è possibile inserire il token di accesso del proprio bot Telegram. 

**N.B.** Il token è una stringa di 46 caratteri rilasciata da [BotFather](https://telegram.me/botfather), **NON** condividere con nessuno questo dato!

Da questa schermata è inoltre possibile settare la cadenza con cui l'allarme andrà a controllare eventuali nuovi messaggi sul bot Telegram, variando il valore del parametro **Refresh Messaggi**.

Di default l'allarme controllerà i messaggi ogni 3 secondi, si **sconsiglia** di andare al disotto di questo valore.

E' disponibile una guida per creare il proprio bot Telegram a [questo indirizzo](https://github.com/GeekyIdea/SmartHomeAlarm/wiki/Bot-Telegram).


# Utenti Bot Telegram Abilitati
![](https://raw.githubusercontent.com/GeekyIdea/SmartHomeAlarm/master/img/Utenti%20Telegram.jpg)

Da questa schermata è possibile settare la privacy del proprio bot Telegram. Si **sconsiglia** fortemente di rendere il bot pubblico, in questa modalità **qualsiasi persona** a conoscenza del nickname del vostro bot potrà prendere il controllo dell'allarme. 

E' consigliabile pertanto inserire manualmente gli id utente Telegram abilitati a gestire la centrale d'allarme.

**N.B.** Per conoscere il proprio id utente Telegram basterà lanciare il comando **/getid** nel proprio bot.