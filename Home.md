
# Monster Hunter RPG
## Descrizione generale
Monster Hunter RPG è un gioco di ruolo a turni realizzato in Java con interfaccia grafica JavaFX. L’eroe affronta in sequenza Goblin, Orco e Drago. Il giocatore può scegliere tra un attacco rapido, che colpisce sempre, e un attacco potente, che ha il 70% di probabilità di colpire.

Il gioco comprende combattimento, progressione del rank e salvataggio e caricamento della partita in formato JSON. Le regole di combattimento e la gestione dei dati sono organizzate separatamente dalla visualizzazione JavaFX, così da rendere più semplice aggiungere nuove funzionalità e altre interfacce in futuro.
## Funzionalità implementate
- L’eroe inizia la partita con 30 punti vita e rank 1.
- I mostri vengono affrontati in sequenza:
  - Goblin: 12 punti vita;
  - Orco: 18 punti vita;
  - Drago: 25 punti vita.
- Il giocatore sceglie tra due attacchi:
  - Rapido: infligge 5 danni e colpisce sempre;
  - Potente: infligge 10 danni e ha il 70% di probabilità di colpire.
- Dopo l’attacco dell’eroe, un mostro ancora vivo contrattacca e infligge 2 danni.
- Quando un mostro viene sconfitto entra subito quello successivo. L’eroe conserva i punti vita rimanenti.
- Ogni mostro sconfitto aggiunge un punto alla progressione del rank. Dopo tre punti l’eroe sale di rank e il progresso riparte da zero.
- L’interfaccia mostra l’arena, i personaggi, le barre dei punti vita, il rank, la barra di progresso e i messaggi di combattimento.
- La partita termina con la vittoria quando tutti i mostri sono sconfitti o con la sconfitta quando l’eroe arriva a zero punti vita.
- È possibile salvare e caricare una partita, inclusi il rank e il progresso verso il rank successivo.
Attualmente il rank non modifica i punti vita o i danni: rappresenta una progressione visibile, che potrà essere collegata a bonus o abilità in una versione futura.
## Organizzazione e responsabilità delle classi
Tutte le classi Java appartengono al package principale it.unicam.cs.mpgc.rpg125861.
### controller
- GameController riceve le azioni richieste dall’interfaccia, coordina attacchi e avanzamento del rank e rende disponibili i dati necessari all’aggiornamento della schermata. Prepara inoltre i dati da salvare.
- GameFactory crea una nuova partita con l’eroe, i mostri e i servizi necessari. In fase di caricamento ricostruisce la partita a partire dai dati salvati.
### entity
- Hero rappresenta l’eroe e conserva il suo nome, i punti vita, il rank e il progresso verso il rank successivo.
- Monster rappresenta un mostro e conserva nome, punti vita e danno d’attacco.
### service
- GameService coordina lo stato e la progressione della partita, inclusi il mostro corrente, il passaggio al successivo e la registrazione delle sconfitte.
- CombatService applica le regole degli attacchi dell’eroe e dei contrattacchi dei mostri.
- RankProgressionService applica le regole di avanzamento del rank. La soglia predefinita è di tre mostri sconfitti; la classe permette di fornire una soglia diversa.
### persistence
- GameRepository definisce le operazioni per salvare e caricare una partita, senza vincolare il resto dell’applicazione a uno specifico formato.
- GameSaveData raccoglie i dati necessari a riprendere una partita, inclusi nome e punti vita dell’eroe, rank e progresso, indice del mostro corrente e punti vita dei mostri.
- JsonGameRepository implementa GameRepository leggendo e scrivendo i dati in un file JSON.
### view
- GameView organizza l’interfaccia grafica e collega i controlli alle azioni del gioco.
- GameArenaView mostra l’arena di combattimento e coordina la visualizzazione dei personaggi.
- HeroView mostra l’immagine dell’eroe.
- MonsterView mostra l’immagine del mostro corrente.
- BattleStatusView mostra le informazioni sul combattimento e le barre dei punti vita e del rank.
## Avvio dell’applicazione
MainApp è il punto di avvio dell’applicazione JavaFX e crea la finestra principale.
## Avvio del progetto
Il progetto richiede JDK 25 e include Gradle Wrapper, quindi non è necessario installare Gradle separatamente.

Per compilare ed eseguire su Linux o macOS:
./gradlew build
./gradlew run
Su Windows PowerShell si usano i comandi equivalenti:
.\gradlew.bat build
.\gradlew.bat run
## Organizzazione dei dati e persistenza
La persistenza è realizzata con il file savegame.json, gestito da JsonGameRepository tramite l’interfaccia GameRepository. Il file viene creato nella directory di esecuzione dell’applicazione.

GameSaveData contiene i dati necessari a riprendere la partita: nome e punti vita dell’eroe, rank e progresso, indice del mostro corrente e punti vita dei mostri. GameController prepara i dati al salvataggio; durante il caricamento, JsonGameRepository li legge e GameFactory ricostruisce gli oggetti di gioco e ne ripristina lo stato.

I salvataggi creati prima dell’introduzione del rank possono non contenere i campi relativi alla progressione. In quel caso vengono usati i valori iniziali: rank 1 e progresso zero. Un JSON non valido o con dati obbligatori mancanti causa un errore di caricamento.

GameRepository separa le operazioni richieste dall’applicazione dal formato usato per memorizzare i dati. In futuro si può aggiungere un’altra implementazione per usare, per esempio, un database.
## Estendibilità e possibili sviluppi
La separazione tra interfaccia, servizi, entità e persistenza offre punti distinti in cui introdurre nuove funzionalità.
- Nuove regole del rank: RankProgressionService riceve la soglia di avanzamento. In futuro la regola può essere estesa per usare soglie diverse per ogni rank, assegnare più punti per mostri difficili o concedere abilità e bonus al passaggio di livello. La relativa logica rimarrebbe separata dai dati dell’eroe e dall’interfaccia.
- Nuovi mostri: attualmente la sequenza e le statistiche sono definite in GameFactory. Per ampliare il catalogo si può introdurre una classe o un catalogo di definizioni dei mostri con nome, punti vita, danno e immagine. Le immagini dovranno essere associate ai nuovi mostri tramite MonsterView.
- Salvataggi più flessibili: il salvataggio attuale si basa sull’indice del mostro e sull’ordine della sequenza. Aggiungere o riordinare mostri richiede quindi di aggiornare coerentemente la gestione dei dati salvati. Per rendere i salvataggi più robusti, si possono assegnare identificatori stabili ai mostri e usarli nel JSON al posto della sola posizione nella lista.
- Nuove regole di combattimento: CombatService contiene le regole attuali dei due attacchi e dei contrattacchi. Si possono aggiungere nuovi attacchi o strategie di combattimento mantenendo separata la loro logica dal codice dell’interfaccia.
- Nuove interfacce: l’interfaccia attuale usa JavaFX, mentre le regole di gioco sono gestite da servizi ed entità. In futuro si può sviluppare una nuova interfaccia, per esempio web o mobile, riutilizzando la logica di gioco e sostituendo la parte di presentazione.
- Altri sistemi di persistenza: si può creare una nuova implementazione di GameRepository, per esempio per un database o un servizio remoto, senza dover modificare le regole di combattimento.
## Dichiarazione sull’uso di strumenti di AI
Durante lo sviluppo del progetto ho utilizzato ChatGPT principalmente come strumento di supporto per approfondire e consolidare le conoscenze acquisite durante le lezioni, in particolare per quanto riguarda il linguaggio Java, la gestione dei dati in formato JSON e lo sviluppo di interfacce grafiche tramite JavaFX.

Lo strumento è stato utilizzato soprattutto per chiarire concetti teorici, comprendere il funzionamento di alcune funzionalità e approfondire le modalità di utilizzo delle tecnologie impiegate nel progetto. In alcune occasioni è stato inoltre utile per analizzare errori riscontrati durante lo sviluppo e valutare possibili soluzioni a problematiche tecniche.

ChatGPT ha rappresentato quindi un supporto consultivo e didattico durante il percorso di realizzazione del progetto, contribuendo alla comprensione degli strumenti utilizzati e delle scelte progettuali. Le decisioni relative all’organizzazione, alle funzionalità e all’implementazione finale del progetto sono state prese autonomamente, verificando direttamente il comportamento dell’applicazione.
## Tecnologie
- Java
- JavaFX
- JSON
- Gradle