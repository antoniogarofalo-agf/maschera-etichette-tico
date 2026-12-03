# Maschera Etichette TICO

Applicazione web installabile per generare file Excel di etichette TICO in formato A4. Apri `index.html` in un browser moderno; per usare ExcelJS e SheetJS è necessaria una connessione Internet. La modalità PWA si installa dal pulsante dell'app o dal menu del browser dopo la pubblicazione su HTTPS.

L'app supporta le griglie 2 × 4, 1 × 2 e un formato personalizzato (numero di righe/colonne e dimensioni in millimetri), quattro righe di testo per etichetta e l'adattamento indipendente del carattere di ogni riga. L'area del testo mantiene un margine stampato di almeno 5 mm su ogni lato dell'etichetta.

Versione condivisibile: https://antoniogarofalo-agf.github.io/maschera-etichette-tico/

## Pubblicazione su GitHub Pages

La pagina principale è `index.html`. Nel repository, apri **Settings > Pages**, seleziona **Deploy from a branch**, scegli `main` e `/ (root)`, quindi salva. L'indirizzo del sito sarà `https://<utente-o-organizzazione>.github.io/<repository>/`.

## Applicazione desktop Windows

Il pacchetto desktop è nella cartella `desktop`. Per rigenerarlo servono Node.js 22 o successivo:

```powershell
cd desktop
npm install
npm run dist:windows
```

La versione portatile e il pacchetto ZIP sono generati in `dist-desktop`. Per creare l'installer Windows, compila `desktop\\installer.iss` con `ISCC.exe` dopo la build.
