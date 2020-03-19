Dopo avere creato una classroom, possiamo inziare a popolarla di esercizi. 
Partendo dal sito di [GitHub Classroom](https://classroom.github.com/classrooms), selezionate la vostra classroom.

Per creare un assignment, è necessario creare una repo su GitHub che contenga la traccia dell'esercizio e il codice di esempio, se presente. 

## Procedura passo-passo per creazione repository assigment

* Nel **README** di questa repository trovate tutti gli esempi da usare per creare esercizi. **Nel caso di esercizi C**, il punto di partenza è [questa repository](https://github.com/necst/tmplt-assignment-c).
* Ora è necessario creare una nuova repository a partire da quella di esempio. Ci sono due modi per farlo, nel caso uno non funzioni.
1. **Crea una nuova repository vuota**: nella pagina della org (ad esempio **IEIM**) selezionare il bottone verde con un libro e creare una nuova repo. Dare un nome e una descrizione, e lasciarla pubblica. Fare **Create repository**, e nella pagina seguente, fare **Import code**. Incolla il link alla [repository di esempio](https://github.com/necst/tmplt-assignment-c), e aspetta! :sunglasses:**Pro-tip:** se la fase d'importazione sembra bloccarsi, clicca sul nome della repo al centro! L'interfaccia di GitHub non è molto reattiva
2. **Fai una fork della repo di esempio**: dalla [repository di esempio](https://github.com/necst/tmplt-assignment-c), clicca in alto a destra **Fork**, e seleziona l'org desiderata (ad esempio **IEIM**). Rinomina il repo. ⚠️Sembra che questa cosa possa essere fatta una sola volta però, quindi meglio il metodo 1!
* In entrambi i casi, fai diventare la repo un **template**. Dalla pagina della repo, clicca **Settings**, e poi spunta **Template repository**. Questo permette la creazione di tante repo a partire da questa, una per ogni studente
* A questo punto, abbiamo una repository da cui partire. **Ci sono altre 3 cose che dobbiamo fare**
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