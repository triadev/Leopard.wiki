Leopard bietet für Elasticsearch eine Abfragesprache an, die Eloquent-Models als Basis nutzt. Mithilfe dieser Models können Dokumente durchsucht werden.

Jede Abfrage gibt ein Object zurück, welches das Suchergebnis beinhaltet.
>Triadev\Leopard\Model\SearchResult
```php
int: time needed to execute the query
$result->took();

bool
$result->timedOut();

int: number of matched documents
$result->totalHits();

Illuminate\Support\Collection: collection of searchable eloquent models
$result->hits();
```

## Bool
Bei jeder Abfrage, die auf Bool basiert, kann der Bool-Status verändert werden.
>Default bool state: must
```php
Leopard::search()->termLevel(function (TermLevel $termLevel) {
    $termLevel
        ->must()
            ->term('FIELD', 'VALUE')
        ->mustNot()
            ->term('FIELD', 'VALUE')
        ->should()
            ->term('FIELD', 'VALUE')
        ->filter()
            ->term('FIELD', 'VALUE');
})->get()
```

## Match all
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\TermLevel;

Leopard::search()->termLevel(function (TermLevel $termLevel) {
    $termLevel->matchAll();
})->get()
```

## TermLevel
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\TermLevel;

Leopard::search()->termLevel(function (TermLevel $termLevel) {
    $termLevel->filter()->term('FIELD', 'VALUE');
})->get()
```

## Fulltext
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\Fulltext;

Leopard::search()->fulltext(function (Fulltext $fulltext) {
    $fulltext->must()->match('FIELD', 'QUERY');
})->get()
```

## Geo
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\Geo;
use Triadev\Leopard\Model\Location;

Leopard::search()->geo(function (Geo $geo) {
    $geo->filter()->geoDistance('FIELD','10km', new Location(1, 2));
})->get()
```

## Joining
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\Joining;

Leopard::search()->joining(function (Joining $joining) {
    $joining->nested('PATH', function (Search $search) {
        $search->termLevel(function (TermLevel $termLevel) {
            $termLevel->filter()->term('FIELD', 'VALUE')
        });
    });
})->get()
```
