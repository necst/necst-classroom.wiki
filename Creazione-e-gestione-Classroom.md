# Creazione di un'organizzazione

Le Github Classroom devono essere associate ad un'organizzazione (**org**, in breve). L'org (ad esempio quella del Necst) serve a raggruppare repository e utenti. Nel nostro caso, le repository sono i template degli esercizi e le repo che rappresentano gli studenti degli esercizi (vedi [Creare Esercizi](#creare-esercizi) per altri dettagli), mentre gli utenti sono gli Admin e i Teacher Assistant (TA) della Classroom.
*Non serve che gli studenti siano parte dell'organizzazione!*

Un'org può contenere più classroom, quindi questo processo deve essere fatto solo una volta per ogni insieme di classroom. Ad esempio, possiamo creare un'org per **IEIM**. E' sconsigliato usare un'org esistente (tipo quella del Necst), perchè vengono create numerose repo per ogni studente, e le repo già presenti nell'org verrebbero sommerse! :fearful:  

## Procedura passo-passo:

* Per creare un'org, collegarsi a Github con il proprio account personale
* Cliccare (in alto a destra) sull'icona del profilo
* Selezionare "Settings", poi "Organizations"
* In alto a destra, "New organization"
* Selezionare il piano gratuito. **Non so se come Polimi abbiamo accesso agli altri piani, ma non ci servono**
* Dare il nome all'org, ad esempio **IEIM**
* Inserire una mail di contatto. Consiglio di creare una mail ad-hoc, perchè verrà sommersa di notifiche ogni volta che qualcuno si iscrive ad un esercizio o invia una soluzione. Si possono disabilitare le notifiche, ma ci può essere utile tenerle attive e mandarle su una mail ad-hoc
* *"This organization belongs to"*: possiamo mettere "My personal account", inserire altri valori (tipo *Necst* o *Politecnico di Milano* non sembra necessario)
* Next. Qui è possibile invitare altri Admin o TA, ma si può fare anche dopo
* **Finito!** :heavy_check_mark: Ora possiamo passare a creare classi ed esercizi 

# Creazione di una Github Classroom

Dopo avere creato l'org, o scelto una org esistente, possiamo creare una Github Classroom, che funge da contenitore per gli esercizi. Possiamo avere pià classroom nella stessa org, ad esempio **IEIM-2020**, **IEIM-2021**, eccetera.

## Procedura passo-passo:

* Collegarsi al [sito di Classroom](https://classroom.github.com/), e fare login
* Cliccare su "New Classroom"
* Scegliere l'org creata in precedenza (ad esempio **IEIM**)
* :warning:**Importante**:warning:: la prima volta che viene creata una classroom, probabilmente non vedrete la vostra org tra quelle disponibili. E' necessario dare il permesso a Gihub Classroom di creare repo nella vostra org. Dalla pagina di selezione org, cliccate in basso su "Don't see your organization? You need to grant us access first", e nella pagina che si apre cercate (in fondo) la vostra org e cliccate **Grant**. Tornate sulla pagina di prima (selezione org), e ricaricate la pagina. Ora dovrebbe esserci!
* Date il nome alla classe, ad esempio **IEIM-2020**
* Vi viene fornito un link che potete fornire ad **admin** e **TA** per farli iscrivere alla classe
* :warning:**Importante**:warning:: è necessario che le persone a cui mandi il link siano owner della org di cui la classroom è parte, altrimenti il link li rimanda a un **404**. Per farli diventare owner, aprire la pagina della org (ad esempio **github.com/ieim**), andare sulla scheda **People**, e aggiungere gli ID Github delle persone desiderate. Quando richiesto, impostarli come **Owner**

