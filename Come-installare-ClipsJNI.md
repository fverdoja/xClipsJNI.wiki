# Windows
Su Windows versione a 32-bit, dopo aver scaricato il progetto è necessario copiare il file `CLIPSJNI.dll` (che trovate dentro la cartella CLIPSJNI [1]) nella cartella corrispondente al `java.library.path`. 
Potete trovare il `java.library.path` con il metodo java 
```
System.getProperty("java.library.path");
```
In genere la cartella è `C:\Windows\System32`. 

A questo punto potete importare in qualsiasi progetto il file `CLIPSJNI.jar` (trovate anch'esso dentro la cartella CLIPSJNI) come un qualsiasi jar file.

[1] Per architetture Windows a 64-bit utilizzate invece il file `CLIPSJNI.dll` contenuto nell'archivio disponibile [a questo indirizzo](http://www.di.unito.it/~piovesan/CLIPSJNI%2064-bit.zip).


# Mac

Su Mac Os, dopo aver scaricato il progetto, è necessario copiare il file `libCLIPSJNI.jnilib` (che trovate dentro la cartella CLIPSJNI) nella cartella corrispondente al `java.library.path`.

Potete trovare il `java.library.path` con il metodo java 
```
System.getProperty("java.library.path");
```
In genere la cartella è `/library/java/extensions`. 

A questo punto potete importare in qualsiasi progetto il file `CLIPSJNI.jar` (trovate anch'esso dentro la cartella CLIPSJNI) come un qualsiasi jar file.

# Linux

Su Linux, oltre a dover copiare la native library nelle `java.library.path` (come per gli altri due sistemi operativi) è anche necessario compilare prima il codice sorgente.

Una guida completa (in italiano) per l'intero processo può essere reperita [a questo indirizzo](http://pimpmylinux.wordpress.com/2011/05/24/compilare-clipsjni-su-linux-32-e-64-bit/).