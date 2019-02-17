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

aprite il file id_rsa.pub e copiate tutta la stringa interna e copiatela nel file di configurazione di ssh in HA 

{
  "authorized_keys": [
    "ssh-rsa stringa completa"
  ],
  "password": "creata precedentemente"
}
sotto windows:

Per generare una chiave con [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), è necessario:

1. Scaricare e lanciare il generatore puttygen.exe.

2. Nella sezione "Parameters" scegli SSH2 DSA e clicca su Generate.

3. Sposta il mouse in modo casuale nella piccola schermata per generare le coppie di chiavi.

4. Inserisci un commento chiave che identifichi la chiave (utile quando si utilizzano più chiavi SSH).

5. Digita la passphrase e confermala. La passphrase viene utilizzata per proteggere la chiave. Ti verrà chiesta quando ti connetti tramite SSH.

6. Clicca su "Save private key" per salvare la tua chiave privata.

7. Clicca su "Save public key" per salvare la tua chiave pubblica.
Questo vi aiuterà a capire dove è avvenuto l'errore in HA se non si avvia