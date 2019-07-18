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

`http://localhost:8080/logicalfilter/$not?field1=indicator_type_code&value1="COMMON_RES"`

    {
        "ms": "\"PT\"",
        "ms_name": "\"Portugal\"",
        "cci": "\"2014PT16M2OP004\"",
        "ver": 1.6,
        "title": "\"Azores - ERDF/ESF\"",
        "fund": "\"ESF\"",
        "indicator_type_code": "\"OESF\"",
        "ind_code": "\"CO17\"",
        "ind_group_code": "\"CO17\"",
        "indicator_short_name": "\"Other disadvantaged\"",
        "indicator_long_name": "\"Other disadvantaged\"",
        "to": 9,
        "to_short": "\"Social Inclusion\"",
        "priority_code": "\"9\"",
        "investment_priority": "\"9i\"",
        "measure_code": "\"VOID\"",
        "focus_area_code": "\"VOID\"",
        "target_value": 0,
        "measurement_unit": "\"Number\"",
        "nominator": 0,
        "denominator": "",
        "is_division": "\"N\"",
        "year": 2015,
        "ir_ver": 2017.1,
        "forecast_value": "",
        "forecast_nominator": "",
        "forecast_denominator": "",
        "implemented_value": "\"773\"",
        "implemented_nominator": "\"773\"",
        "implemented_denominator": "",
        "visualize_by_to": "\"Y\"",
        "visualize_by_ms": "\"Y\"",
        "ms_op_coverage": null,
        "finance_coverage": null,
        "ind_group_name": null
    },
    {
        "ms": "\"ES\"",
        "ms_name": "\"Spain\"",
        "cci": "\"2014ES06RDRP009\"",
        "ver": 2.1,
        "title": "\"Cataluña  - Rural Development\"",
        "fund": "\"EAFRD\"",
        "indicator_type_code": "\"SPECIFIC_RES\"",
        "ind_code": "\"%\"",
        "ind_group_code": "\"%\"",
        "indicator_short_name": "\"%\"",
        "indicator_long_name": "\"%\"",
        "to": 3,
        "to_short": "\"Competitiveness of SMEs\"",
        "priority_code": "\"P3\"",
        "investment_priority": "\"VOID\"",
        "measure_code": "\"VOID\"",
        "focus_area_code": "\"3A\"",
        "target_value": 342,
        "measurement_unit": "\"Nº de operaciones\"",
        "nominator": 342,
        "denominator": "",
        "is_division": "\"N\"",
        "year": 2015,
        "ir_ver": 2015.1,
        "forecast_value": "\"2\"",
        "forecast_nominator": "\"2\"",
        "forecast_denominator": "",
        "implemented_value": "",
        "implemented_nominator": "",
        "implemented_denominator": "",
        "visualize_by_to": "\"Y\"",
        "visualize_by_ms": "\"Y\"",
        "ms_op_coverage": null,
        "finance_coverage": null,
        "ind_group_name": null
    }