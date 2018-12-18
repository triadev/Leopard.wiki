## Make the eloquent model searchable
Um ein eloquent model suchbar/indexierbar zu machen, muss der Searchable Trait hinzugefügt werden. Dieser beinhaltet Methoden, um Daten mithilfe von Elasticsearch effektiver und performanter zu durchsuchen.

```php
use Illuminate\Database\Eloquent\Model;
use Triadev\Leopard\Searchable;

class Example extends Model
{
    use Searchable;
}
```

## Speicherung von Daten
Eloquent-Models werden automatisch mit Elasticsearch synchronisiert. (Create/Update) Sollte dieses für ein Model nicht gewünscht sein, kann diese Funktionalität mit der Property-Variable ```$syncDocument``` deaktiviert werden.
```php
/** @var bool */
public $syncDocument = false;
```

Um individuell zu definieren, welche Daten aus dem Eloquent Model in Dokumenten abgelegt werden soll, stehen zwei Methoden zur Verfügung.

>Default: Das komplett Array aus $model->toArray() wird in einem Dokument abgelegt.

### Property: $searchable
```php
/** @var array */
public $searchable = ['id', 'name', 'email'];
```

### Method: buildDocument()
```php
public function buildDocument() : array
{
    return [
        'id' => $this->getAttribute('id'),
        'name' => $this->getAttribute('name'),
        'email' => $this->getAttribute('email')
    ];
}
```

## Index
Leopard nutzt als Index für Elasticsearch die globale ENV-Variable ```LEOPARD_INDEX```. Überschrieben werden kann der Default-Index über die Property-Variable:
```php
/** @var string */
public $documentIndex = 'INDEX';
```

## Type
Leopard nutzt als Type für Elasticsearch den Tabellennamen des Eloquent-Models ```$model->getTable()```. Überschrieben werden kann der Default-Type über die Property-Variable:
```php
/** @var string */
public $documentType = 'TYPE';
```

