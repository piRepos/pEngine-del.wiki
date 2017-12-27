Le risorse sono tutti gli elementi del motore grafico che hanno bisogno di essere caricati
e sono gestite principalmente da 2 classi: `PartialResource`, `Resource`.

## `PartialResource`

Eredita da pObject e rappresenta una risorsa che non può caricarsi autonomamente ma ha bisogno
di un'altra risorsa che la carichi o che completi il suo caricamento.

> Una regione di una texture è una `PartialResource` perchè ha bisogno che la risorsa della texture
principale si carichi a priori.

### Dipendenze

E possibile specificare delle dipendenze della risorsa (altre risorse da caricare prima di questa)
mediante l'uso dell'attributo `[Dependency]`.

Questo attributo provvederà ad aggiungere la proprietà sul quale è applicato come risorsa dal quale
dipende la risorsa principale.

```

public class DependentResource : Resource
{
    public DependentResource(Resource dependence)
        : base()
    {
        Dependence = dependence;
    }

    /// <summary>
    /// Dependency.
    /// </summary>
    [Dependency(Load = true, Async = true)]
    Resource Dependence { get; }
}

```

### Eventi

Gli eventi delle risorse sono eseguiti nel thread di origine se viene chiamato `Load` e in un
thread ausiliario worker se viene chiamato `LoadAsync`, è possibile anche scegliere il thread
in cui verranno chiamati gli eventi specificando in `Load` e `LoadAsync` il parametro `scheduler`
che passerà uno scheduler del thread in cui si vuole chiamare gli eventi.

- Loaded: Triggerato quando la risorsa finisce di caricare
- Aborted: Triggerato quando la risorsa fallisce nel caricamento

### Funzioni interne

- `OnLoad()`: Va fatto necessariamente l'override per implementare il caricamento interno della risorsa
- `OnComplete()`: Override opzionale, azioni da svolgere alla fine del caricamento
- `OnAbort(PartialResource res, Exception e)`: Gestisce un'eccezione di caricamento, ritorna true se l'eccezione è gestita, false altrimenti.

### Informazioni

La classe contiene anche un campo `UsedSpace` che viene usato per capire quanto spazio occupa la
risorsa in RAM e un campo `State` che contiene lo stato di caricamento della risorsa.

## `Resource`

Eredita da `PartialResource` e contiene semplicemente i metodi `Load` e `LoadAsync` già citati nella sezione
Eventi che consentono di caricare la risorsa in modo sincrono e asincrono.

Prima di caricare la risorsa verranno caricate tutte le dipendenze di essa.