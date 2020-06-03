## Documentazione SRS COVID-APP
**1 Introduzione** 

1.1 Propositi
 
1.2 Obiettivi
 
1.3 Definizioni, acronimi ed abbreviazioni 

1.4 Riferimenti 

1.5 Panoramica
 
**2 Descrizione generale**
 
2.1 Prospettive del prodotto
 
2.2 Funzionalità del prodotto 

2.3 Caratteristiche utente 

2.4 Vincoli generali
 
2.5 Assunzioni e dipendenze
 
**3 Requisiti specifici** 
3.1 Requisiti di interfaccia esterna
 
3.1.1 Interfaccia utente 

3.1.2 Interfaccia hardware 

3.1.3 Interfaccia software 

3.1.4 Interfaccia di comunicazione 

3.2 Requisiti funzionali 

3.2.1 Visualizzazione contagi mondiali

3.2.1.1 Introduzione 

3.2.1.2 Input
 
3.2.1.3 Elaborazione 

3.2.1.4 Output

3.2.2 Visualizzazione nuovi contagiati mondiali

3.2.2.1 Introduzione 

3.2.2.2 Input 

3.2.2.3 Elaborazione 

3.2.2.4 Output

3.2.3 Visualizzazione morti mondiali

3.2.3.1 Introduzione 

3.2.3.2 Input 

3.2.3.3 Elaborazione 

3.2.3.4 Output

3.2.4 Visualizzazione contagi totali in ogni paese

3.2.4.1 Introduzione 

3.2.4.2 Input 

3.2.4.3 Elaborazione 

3.2.4.4 Output

3.2.5 Visualizzazione nuovi contagi in ogni paese

3.2.5.1 Introduzione 

3.2.5.2 Input 

3.2.5.3 Elaborazione 

3.2.5.4 Output

3.2.6 Visualizzazione morti totali in ogni paese

3.2.6.1 Introduzione 

3.2.6.2 Input 

3.2.6.3 Elaborazione 

3.2.6.4 Output

3.3 Requisiti di prestazione 

3.4 Vincoli di progetto

## 1 Introduzione
1.1 Propositi
 
Il proposito di questo documento è quello di specificare i requisiti del sistema software “COVID-APP” per facilitarne la realizzazione e la validazione. Questo documento è redatto seguendo le indicazioni contenute nel documento “IEEE Recommended Practice for Software Requirements Specifications” avente riferimento IEEE Std 830-1993 (Revision of IEEE Std 830-1984).

1.2 Obbiettivi

L'obbiettivo è quello di poter realizzare un app che consenta di monitorare i casi di contagio e i morti giornalmente nel mondo e in ciascun paese.

1.3  Definizioni, acronimi ed abbreviazioni 

Nessuno.

1.4 Riferimenti 

Nessuno.

1.5 Panoramica 

La restante parte di questo documento contiene una descrizione dettagliata e approfondita delle funzionalità richieste al sistema software “COVID-APP” secondo gli obiettivi espressi al punto 1.2.

## 2 Descrizione generale
2.1 Prospettive del prodotto 

Il sistema software “COVID-APP” non è parte e non deve integrarsi in alcun sistema software, essendo un sistema completamente autonomo.

2.2 Funzionalità del prodotto
 
Il sistema software "COVID-APP" deve:

 - Mostrare i dati dei contagi mondiali
 - Mostrare i dati dei nuovi contagi mondiali
 - Mostrare i dati dei morti mondiali
 - Mostrare i dati dei contagi di ciascun paese
 - Mostrare i dati dei nuovi contagi di ciascun paese
 - Mostrare i dati dei morti di ciascun paese
 
2.3 Caratteristiche utente 

Il sistema software “COVID-APP” è rivolto ad una utenza senza particolari conoscenze informatiche. All’utente è richiesta solamente una conoscenza informatica di base (alfabetizzazione informatica).

2.4 Vincoli generali

Nessuno.

2.5 Assunzioni e dipendenze 

L'app potrà funzionare si su computer,ma la finalità è il corretto funzionamento su smartphone.

## 3 Requisiti specifici
3.1 Requisiti di interfaccia esterna

Il sistema software “COVID-APP” deve essere dotato di un’interfaccia amichevole, con menu a tendina, finestre e grafici.

3.1.2 Interfaccia hardware
 
Il sistema software “COVID-APP” non deve interfacciarsi con nessun sistema hardware.

3.1.3 Interfaccia software

Il sistema software “COVID-APP” non deve interfacciarsi con nessun sistema software.

3.1.4 Interfaccia di comunicazione
 
Il sistema software “COVID-APP” non richiede l’uso di una particolare interfaccia di comunicazione se non lo schermo del dispositivo in utilizzo.

3.2 Requisiti funzionali

**3.2.1 Visualizzazione contagi mondiali**

3.2.1.1 Introduzione

 Consente all'utente di visualizzare i dati mondiali dei contagi da covid-19.
 
3.2.1.2 Input 

Nessuno.

3.2.1.3 Elaborazione
 
Vengono visualizzati i dati relativi ai contagi mondiali in una pagina a parte che contiene la somma totale dei contagiati dei singoli paesi.

3.2.1.4 Output

Visualizzazzione contagi mondiali.

**3.2.2 Visualizzazione nuovi contagiati mondiali**

3.2.2.1 Introduzione
 
Consente all'utente di poter visualizzare i dati aggiornati in tempo quasi reale,relativamente ai nuovi contagiati da covid-19 nel mondo.

3.2.2.2 Input
 
Nessuno.

3.2.2.3 Elaborazione
 
I dati dei nuovi contagiati vengono mostrati nella stessa pagina dove sono presenti i dati dei contagiati mondiali,e si vanno a sommare ai contagiati totali nel mondo.

3.2.2.4 Output

Visualizzazione nuovi contagiati mondiali.

**3.2.3 Visualizzazione morti mondiali**

3.2.3.1 Introduzione
 
Consente all'utente di poter visualizzare i dati relativamente ai morti totali nel mondo da covid-19.

3.2.3.2 Input 

Nessuno.

3.2.3.3 Elaborazione 

Vengono visualizzati i dati relativi ai morti mondiali in una pagina a parte che contiene la somma totale dei morti di ogni paese.

3.2.3.4 Output

Visualizzazione morti mondiali.

**3.2.4 Visualizzazione contagi totali in ogni paese**

3.2.4.1 Introduzione
 
Consente all'utente di visualizzare i dati nei singoli paesi dei contagi da covid-19.

3.2.4.2 Input 

Nessuno.

3.2.4.3 Elaborazione
 
In una pagina è presente una lista di tutti i paesi del mondo con i relativi dati,in questo caso ci interessano però,i dati relativi ai contagi totali del paese.

3.2.4.4 Output

Visualizzazione contagi totali in ogni paese.

**3.2.5 Visualizzazione nuovi contagi in ogni paese**

3.2.5.1 Introduzione 

Consente all'utente di poter visualizzare i dati aggiornati in tempo quasi reale,relativamente ai nuovi contagiati da covid-19 in ogni singolo paese.

3.2.5.2 Input 

Nessuno.

3.2.5.3 Elaborazione 

I dati dei nuovi contagiati vengono mostrati nei dati relativi al singolo paese e si sommano al dato dei contagiati totali in quel paese.

3.2.5.4 Output

Visualizzazione nuovi contagi in ogni paese.

**3.2.6 Visualizzazione morti totali in ogni paese**

3.2.6.1 Introduzione 

Consente all'utente di poter visualizzare i dati relativamente ai morti totali in ogni singolo paese da covid-19.

3.2.6.2 Input
 
Nessuno.

3.2.6.3 Elaborazione
 
Vengono visualizzati i dati relativi ai morti mondiali nei dati generali relativi al singolo paese e che quindi  contiene la somma totale dei morti dei singoli paesi.

3.2.6.4 Output

Visualizzazione morti totali in ogni paese.

3.3 Requisiti di prestazione
 
Richiesto un tempo di aggiornamento dei dati moderato,al fine di aggiornare se non in tempo reale in tempo quasi reale i dati relativi ai nuovi contagi e morti nel mondo e nei singoli paesi.

3.4 Vincoli di progetto

Nessuno.

