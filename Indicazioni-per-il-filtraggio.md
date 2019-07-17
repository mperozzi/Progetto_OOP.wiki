## Filtri implementati
### Filtri logici
* AND : `$and`
* OR : `$or`
* NOT : `$not`

### Filtri condizionali
* MAGGIORE (>) : `$gt`
* MAGGIORE UGUALE (>=) : `$gte`
* MINORE (<) : `$lt`
* MINORE UGUALE (<=) : `$lte`
* COMPRESO TRA (>=value<=) : `$bt`

***
 
## Tabella dei rooth path per API REST GET
* `/getalldata` --> Per restituire un JSON con tutti i dati del dataset organizzati
* `/getmetadata` --> Per restituire un JSON con i metadati
* `/logicalfilter/operatore?field1=primo campo del dataset sul quale applicare il filtro&value1=valore del campo&field2=secondo campo del dataset sul quale applicare il filtro&value2=valore del campo` --> Per applicare i filtri logici
* `/conditionalfilter/operatore?field=campo numerico del dataset&value=valore sul quale effettuare l'operazione` --> Per applicare i filtri condizionali maggiore, maggiore uguale, minore e minore uguale
* `/conditionalfilter/operatore?field=campo numerico del dataset&value=valore sul quale effettuare l'operazione&value2=altro valore sul quale effettuare l'operazione` --> Per applicare il filtro condizionale compreso tra 
* `/stats/campo numerico del dataset sul quale effettuare la statistica` --> Per ottenere le statistiche complete di un determinato campo
* `/stats/statistica desiderata/campo sul quale effettuare la statistica` ---> Per ottenere la singola statistica di un determinato campo
* `/get/campo del dataset` --> Per ottenere i valori di un determinato campo della tabella

***


### Esempi di filtri