Dopo avere creato una classroom, possiamo inziare a popolarla di esercizi. 
Partendo dal sito di [GitHub Classroom](https://classroom.github.com/classrooms), selezionate la vostra classroom.

Per creare un assignment, è necessario creare una repo su GitHub che contenga la traccia dell'esercizio e il codice di esempio, se presente. 

## Procedura passo-passo per creazione repository assigment

* Nel **README** di questa repository trovate tutti gli esempi da usare per creare esercizi. **Nel caso di esercizi C**, il punto di partenza è [questa repository](https://github.com/necst/tmplt-assignment-c).
* Ora è necessario creare una nuova repository a partire da quella di esempio. Ci sono due modi per farlo, nel caso uno non funzioni.
1. Crea una nuova repository vuota: nella pagina della org (ad esempio **IEIM**) selezionare il bottone verde con un libro e creare una nuova repo. Dare un nome e una descrizione, lasciarla pubblica e non aggiungere o modificare nessun’altra impostazione, quindi proseguire con il pulsante **Create repository**
2. Clona in locale la repository appena creata (trovi il collegamento nella sezione **Quick setup**)
3. All’interno della repository, crea un file vuoto chiamato `.keep` ed esegui il primo commit e push (:warning: questo passaggio, compreso il push è fondamentale per costruire la repository in modo corretto)
4. Scarica come ZIP la repository d’esempio per il tipo di esercizio. Per farlo, visita la pagina della repository d’esempio, seleziona sulla destra **Clone or download** e poi **Download ZIP**
5. Estrai il contenuto dello ZIP appena scaricato all’interno della repository che hai clonato poco fa. :warning: Presta attenzione ad estrarre il contenuto direttamente nella radice della repository, senza sottocartelle intermedie. Inoltre, nel contenuto sono presenti anche file e cartelle nascosti; anche questi è fondamentale che siano copiati. (quick tip per linux\macOs: se l’archivio è stato estratto nella cartella `/abc/tmplt-assignment-c-master` e il repository si trova in `/cdf/repository`, puoi usare il comando `rsync -av /abc/tmplt-assignment-c-master/ /cdf/repository/`, prestando attenzione alle `/` finali; il comando farà tutto quanto richiesto in questo passaggio)
6. Fai commit e push di tutte le modifiche alla repository.
7. Fai diventare la repo un template. Dalla pagina della repo, clicca Settings e poi spunta Template repository. Questo permette la creazione di tante repo a partire da questa, una per ogni studente

A questo punto la repository è pronta per lo sviluppo dell’esercizio.

:warning: NON CREARE PER NESSUN MOTIVO NUOVE BRANCH O TAG IN QUESTA REPOSITORY. :warning:
Farlo attiverà il Workflow che genera i contenuti dinamici del **README**, creando collegamenti che poi gli studenti non saranno in grado di utilizzare. I normali commit non causano nessun problema, puoi farne quanti ne vuoi!

**Ci sono altre 3 cose che dobbiamo fare**
1. **Scrivere il README:** inserire titolo e descrizione dell'esercizio nell'area apposita del template. Non serve modificare il resto del README.
2. **Scrivere il codice di esempio:** modifica il file `exercise.c` come meglio credi. Puoi lasciarlo tutto vuoto, o inserire dei pezzetti di codice per aiutare gli studenti. Se scegli questa opzione, consiglio di delimitare con dei commenti (tipo `////////`) le aree dove gli studenti devono inserire il codice. Puoi anche fare più file, ma non complicare troppo le cose.
3. **Scrivere i file di setup:** se lo ritieni opportuno, puoi modificare i file di setup, come `Makefile`. Puoi anche creare file `.sh` per gestire test-case più complicati, come viene fatto vedere [qui](https://github.com/education/autograding-example-c), in `test.sh`. Leggi [come configurare i test-case](#creare-test-case) per saperne di più


## Procedura passo-passo per creazione assignment

* Cliccare sul bottone verde **New assignment**
* Selezionare *Individual assignment* (non abbiamo ancora provato i **group assignment**)
* Impostare un titolo
* Tenere pubbliche le repo (non possiamo fare altrimenti 🤔)
* **Add starter code**: qui inserisci il link alla repo che hai creato poco fa. Deve essere inserita senza *github.com/* all'inizio! 
* Lascia selezionato **Import starter code using a template repository**
* Deadline: puoi metterla o meno, vedi tu
* **Enable automatic grading**: qui puoi specificare i casi di test. Nella [sezione apposita](#creare-test-case) trovi più informazioni
* Seleziona **Enable feedback pull requests**, questo è utile per poter mettere commenti al codice degli studenti
* Clicca **Create assignment**
* Ora hai un URL (bottone **Copy invitation link**) che può essere dato agli studenti per farli iscrivere

⚠️**Attenzione:⚠️ non sembra possibile modificare il codice dell'esercizio dopo che l'assignment è stato creato.** Puoi cambiare i test, ma non il codice della repo template, perchè gli studenti hanno già fatto delle copie locali dalla repo template al momento della creazione dell'esercizio

### Creare test-case

Esistono vari modi per testare il corretto funzionamento degli esercizi. Il consiglio è di creare almeno 3/4 casi di test, se possibile, per ogni esercizio.

* Dal pannello di creazione/modifica dell'assignment, selezionare **Enable automatic grading** e poi **Add test**
* Seleziona **Input/Output test**. Le altre opzioni danno semplicemente un numero minore di parametri di configurazione, puoi guardarle se vuoi degli esempi di configurazione di test
* Si aprirà un pannello con varie opzioni, spiegate qui sotto
1. **Test name**: il nome del test, metti quello che ti pare
2. **Setup command**: i comandi eseguiti prima del test. Puoi ad esempio fare compilare il codice (cose tipo `gcc exercise.c -o exercise`, oppure `make build`), o installare librerie Python (`sudo -H pip3 install pytest`)
3. **Run command**: il comando per eseguire il test, ad esempio (`./exercise` oppure `make run`). Se il test richiede flag o parametri di input, vanno specificati qui (tipo `./exercise 1 2 3 4`)
4. **Inputs**: stringa che viene inserita nello standard input del programma, e consumata da cose tipo `scanf`
5. **Expected Output**: il risultato atteso del test. Viene confrontato con tutto ciò che viene stampato da `printf` o simili. Se il programma stampa messaggi di testo (tipo `inserisci un valore`), cambiare l'opzione di **Comparison** da **Exact** a **Included** o **Regex**
6. **Timeout**: tenere 10 minuti o valori simili
7. **Points**: punti dati dal test-case, consiglio di metterli in modo che la somma dei punti dei vari test-case dell'esercizio faccia 100

### Tips

* **Passare un array di interi come input**: si può fare mettendo i valori nel **Run command**, tipo `./exercise 1 2 3 4`. All'interno del programma, vengono parsati come

```
for (int i = 0; i < argc - 1; i++) {
    array[i] = atoi(argv[i + 1]);
}
```

* **Passare un array di interi a scanf**: si può fare mettendo i valori, separati da spazi, nel campo **Inputs**, dopodichè vengono parsati come

```
for (int i = 0; i < N; i++) { // Devi sapere il numero N in qualche modo;
    scanf("%d", &array[i]);
}
```

* **Fare test più arzigogolati:** il **Run command** può eseguire script arbitrari, come in [questo caso](https://github.com/education/autograding-example-c/blob/master/test.sh) e in [questo](https://github.com/education/autograding-example-python) (usando Python). Combinando uno script bash con Python puoi anche pensare di generare input casuali, e verificare la correttezza del test come nello script bash sopra.

## Valutare gli studenti

Dalla schermata principale della classroom (trovata da [qui](https://classroom.github.com/classrooms/)) è possible vedere i risultati di ogni studente in ciascun assignment. Per ogni studente, si può vedere se ha passato il test ✔️ o no :x:, dare commenti (pulsate **Review**, ti apre la pull request), vedere i test superati o falliti (**View test**) o vedere il suo codice (**Go to repo**). 
