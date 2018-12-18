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
Um individuell zu definieren, welche Daten aus dem Eloquent Model in Dokumenten abgelegt werden soll, stehen zwei Methoden zur Verfügung.

>Default: Das komplett Array aus $model->toArray() wird in einem Dokument abgelegt.

### Property: $searchable
```php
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

## Elasticsearch
Als Default-Index dient die globale ENV-Variable ```LEOPARD_INDEX```.
Als Default-Type dient der Tabellen-Name des Eloquent-Models: ```$model->getTable()```

### Individual index and type
```php
 /** @var string */
public $documentIndex = 'INDEX';

 /** @var string */
public $documentType = 'TYPE';
```

