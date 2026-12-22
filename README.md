# Sistema di sincronizzazione file con multiprocessing e multithreading

Progetto di fine Modulo 6: prototipo SyncEase per sincronizzare in modo unidirezionale due cartelle.

`destination_folder` diventa una copia coerente di `source_folder`:

- copia i file nuovi
- aggiorna i file se la sorgente è più recente (timestamp)
- rimuove i file presenti solo in destinazione

## Approccio

- **thread** per lettura e scrittura dei file (operazioni I/O)
- **processi** per confrontare sottogruppi di file (lavoro CPU)
- prima si confrontano gli alberi, poi si eseguono le azioni
- un errore su un singolo file viene registrato e non ferma gli altri

La spiegazione completa, i commenti e i test sono nel notebook.

## File

- `sincronizzazione_file_SyncEase.ipynb`: notebook unico del progetto

## Esecuzione su Google Colab

1. Apri il notebook su Colab
2. **Runtime → Esegui tutto**
3. Controlla i tre scenari: pochi file, molti file, sottocartelle

Notebook Colab:

https://colab.research.google.com/drive/16ToE2Im-trdKFZxP0vFKUmVHG4iRGZH1

## Test

I dataset vengono creati dal codice nella cartella `test_sync`:

1. cartella con pochi file
2. cartella con molti file
3. cartella con sottocartelle

Dopo ogni sincronizzazione il notebook verifica percorsi e contenuti. In fondo c'è un confronto tempi tra versione sequenziale e versione parallela.
