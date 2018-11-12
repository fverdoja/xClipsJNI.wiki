Per scaricare i sorgenti del progetto basta andare cliccare sulla tab *Downloads*, qui a sinistra, e cliccare su *Download repository*. In questo modo la versione più recente dei sorgenti verrà scaricata.

Dopo aver scaricato i sorgenti potete avviare il programma da riga di comando (dopo aver controllato di aver installato ClipsJNI come spiegato [[qui|Come installare ClipsJNI]]) lanciando il jar presente nella sottocartella *distribution*, col seguente comando:

    #!bash
    
    java -jar /path/to/distribution/XCLIPSJNI.jar

sostituire `/path/to/distribution/XCLIPSJNI.jar` con il path corretto.

Consigliamo di utilizzare un IDE (come Netbeans o Eclipse) in quanto tutto il processo è semplificato.

## Scaricare i sorgenti e avviare il programma con Netbeans

Descriverò ora come scaricare e avviare il programma con Netbeans, il procedimento per Eclipse è piuttosto simile.

Per prima cosa andate nel menù **Team -\> Git -\> Clone...**, vi si aprirà una finestra; inserite l'indirizzo

    #!url
    
    https://bitbucket.org/fverdoja/xclipsjni.git

e cliccate su **Next \>** (lasciate i campi username e password bianchi). Selezionate il branch `master` e cliccate ancora una volta su **Next \>** e infine su **Finish**

Quando Netbeans avrà finito il download vi chiederà se volete aprire il progetto, ditegli di sì.

A questo punto dovreste vedere il progetto nella lista dei progetti e dovrebbe comparirvi una finestra che vi segnala che c'è un problema non risolto. Cliccate su **Resolve Reference Problems...**.

Ora dovrete indicargli il path al jar di ClipsJNI; questo jar è allegato ai sorgenti, navigate quindi fino a dove avete scaricato i sorgenti, entrate nella cartella *CLIPSJNI* e cliccate sul file `CLIPSJNI.jar`.

A questo punto, prima di avviare il tutto è ancora necessario installare ClipsJNI, fate riferimento a questa pagina per la spiegazione su come fare: [[Come installare ClipsJNI]]

Adesso cliccando con il destro sul nome del progetto e poi su **Run** dovrebbe partire il tutto senza problemi.