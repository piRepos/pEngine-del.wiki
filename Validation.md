La classe base pObject mette a disposizione una serie di attributi che derivano da `Validate`
e che consentono di effettuare delle asserzioni su una proprietà al suo cambiamento.

E possibile estendere il set di validazioni creando nuovi attributi derivanti da Validate.

## `Validate` attribute

Contiene un campo `Predicate` interno che deve essere valorizzato dalle specializzazioni di questo
attributo con un predicato che effettua controlli sulla property.
C'è anche un campo `Error` che consente di personalizzare l'eccezione restituita se il predicato
non viene soddisfatto.

Se al momento dell'assegnamento della property viene generata un'eccezione di validazione e questa
viene gestita con un try & catch, il valore della variabile verrà comunque settato come se fosse
corretto.

### `ValidateRange` attribute

Verifica se una property numerica rientra in un range specificato.

- `Min`: Valore minimo
- `Max`: Valore massimo

Se la property non rispetta questo vincolo viene generata una `FormatException`.