# Binding

Il binding di variabili può essere effettuato solamente fra classi di tipo `pObject` mediante
il metodo `Bind`.

Le entità da bindare devono essere NECESSARIAMENTE delle property in modo che il framework base
possa constatare il cambiamento del valore e queste devono avere l'attributo `[Bindable]`

```
public class Circle : pObject
{
    /// <summary>
    /// Gets or sets the circle radius.
    /// </summary>
    [Bindable(Direction = BindingMode.TwoWay)]
    public double Radius { get; set; }
}

public void TwoWayBinding()
{
    Circle c1 = new Circle(90);
    Circle c2 = new Circle(0);

    // - Apply the binding
    c1.Bind("Radius", c2, "Radius");

    c1.Radius = 20;

    // - Now c2.Radius is 20
}

```

## `Bindable` attribute

Per effettuare un binding entrambe le proprietà coinvolte nel binding devono
avere l'attributo `Bindable`, è possibile specificare dei vincoli al binding:

- `direction` : [default: `TwoWay`] metodo di binding `TwoWay`, `ReadOnly` e `WriteOnly`

## `Bind` function

La funzione `Bind` crea un binding fra 2 proprietà; i parametri della funzione sono i seguenti:

- `source` : Nome della properità da bindare nella classe mittente
- `target` : Oggetto destinatario su cui effettuare il binding
- `destinationProperty` : Nome della properità da bindare nella classe destinatatio
- `direction` : [default: `TwoWay`] direzione del binding `TwoWay`, `ReadOnly` e `WriteOnly`
- `adapterToDestination` : Funzione per convertire dal tipo origine al tipo destinazione
- `adapterToSource` : Funzione per convertire dal tipo destinazione al tipo origine

## `Unbind` function

Rimuove un binding già creato specificando i nomi delle proprietà mittente e destinatario e
l'istanza dell'oggetto destinatario del binding.

- `source` : Nome della properità da bindare nella classe mittente
- `target` : Oggetto destinatario
- `destinationProperty` : Nome della properità da bindare nella classe destinatatio