Una volta attivato SSH come add-on dovrete configurarlo per usarlo con una key univoca 

di protezione ed una password

sotto macos:

nel terminale digitate:

ssh-keygen -b 4096

verrà richiesta la cartella dove salvare i file generati:

/Users/yourname/.ssh/id_rsa (lasciate questa di default)

Enter passphrase (empty for no passphrase): 

Enter same passphrase again: 

inserite una password di vostra scelta:

ripeterla:

(la password sarà la stessa che riporterete nell'add-on ssh di hassio)

andate nella cartella che avete lasciato (o cambiato) di default:

/Users/yourname/.ssh/ (esempio)

aprite il file id_rsa.pub e copiate tutta la stringa interna ed inseritela nel file di configurazione di ssh in HA 

{
  "authorized_keys": [
    "ssh-rsa stringa completa"
  ],
  "password": "creata precedentemente"
}
sotto windows:

Per generare una chiave con [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), è necessario:

Scaricare puttygen.exe, lo trovate in fondo alla pagina del link di PuTTY.

Nella sezione "Parameters" scegli SSH2 DSA e clicca su Generate.

Spostate il mouse in modo casuale nella piccola schermata per generare le coppie di chiavi.

Inserisci un commento chiave che identifichi la chiave (utile quando si utilizzano più chiavi SSH).

Digita la passphrase e confermala. La passphrase viene utilizzata per proteggere la chiave. 

Ti verrà chiesta quando ti connetti tramite SSH.

Clicca su "Save private key" per salvare la tua chiave privata.

Clicca su "Save public key" per salvare la tua chiave pubblica.

aprite il file public key e copiate tutta la stringa interna ed inseritela nel file di configurazione di ssh in HA 

{
  "authorized_keys": [
    "ssh-rsa stringa completa"
  ],
  "password": "creata precedentemente"
}

SSH vi aiuterà a capire dove è avvenuto l'errore in HA se non si avvia 

per accedere su terminale macos digitate "ssh root@ip-HA"

per accedere da windows con putty [guida-ssh](https://www.digitalocean.com/docs/droplets/how-to/connect-with-ssh/putty/)
 
attraverso il comando "hassio ha logs"