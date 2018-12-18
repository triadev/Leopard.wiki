# Searchable eloquent models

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
