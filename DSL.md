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
Leopard::search()->termLevel()
    ->must()
        ->term('FIELD', 'VALUE')
    ->mustNot()
        ->term('FIELD', 'VALUE')
    ->should()
        ->term('FIELD', 'VALUE')
    ->filter()
        ->term('FIELD', 'VALUE')
})->get()
```

### Nested bool query
Eine verschachtelte Query wird über ```bool(\Closure $closure)``` realisiert.
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\TermLevel;
use Triadev\Leopard\Business\Dsl\Search;

Leopard::search()
    ->termLevel()
        ->term('FIELD', 'VALUE')
        ->bool(function (Search $search) {
            $search->termLevel()
                ->term('FIELD', 'VALUE')
                ->bool(function (Search $search) {
                    $search->fulltext()
                        ->match('FIELD1', 'QUERY1')
                        ->matchPhrase('FIELD2', 'QUERY2');
                });
            })
        ->prefix('FIELD', 'VALUE')
    ->get();

--------------------------------------------------
[
    "query" => [
        "bool" => [
            "must" => [
                [
                    "term" => [
                        "FIELD" => "VALUE"
                    ]
                ],
                [
                    "bool" => [
                        "must" => [
                            [...],
                            [...]
                        ]
                    ]
                ],
                [
                    "prefix" => [
                        "FIELD" => [
                            "value" => "VALUE"
                        ]
                    ]
                ]
            ]
        ]
    ]
]
```

## TermLevel
>matchAll, exists, fuzzy, ids, prefix, range, regexp, term, terms, type, wildcard
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\TermLevel;

Leopard::search()->termLevel()->filter()->term('FIELD', 'VALUE')->get();
```

## Fulltext
>match, matchPhrase, matchPhrasePrefix, multiMatch, queryString, simpleQueryString, commonTerms
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\Fulltext;

Leopard::search()->fulltext()->must()->match('FIELD', 'QUERY')->get();
```

## Geo
>geoBoundingBox, geoDistance, geoPolygon, geoShape
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\Geo;
use Triadev\Leopard\Model\Location;

Leopard::search()->geo()->filter()->geoDistance('FIELD','10km', new Location(1, 2))->get();
```

## Compound
>functionScore, constantScore, boosting, disMax
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\Compound;
use Triadev\Leopard\Business\Dsl\FunctionScore;
use Triadev\Leopard\Business\Dsl\Search;

Leopard::search()->compound()->functionScore(
    function (Search $search) {
        $search->termLevel()->term('FIELD1', 'VALUE1');
    },
    function (FunctionScore $functionScore) {
        $functionScore->simple([]);
    }
)->get();
```

## Joining
>nested, hasChild, hasParent
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\Joining;
use Triadev\Leopard\Business\Dsl\Search;

Leopard::search()->joining()->nested('PATH', function (Search $search) {
   $search->termLevel()->filter()->term('FIELD', 'VALUE');
})->get();
```

## Specialized
>moreLikeThis
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\Specialized;

Leopard::search()->specialized()->moreLikeThis('LIKE')->toDsl();
```

## InnerHit
>nestedInnerHit, parentInnerHit
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Query\InnerHit;
use Triadev\Leopard\Business\Dsl\Search;

Leopard::search()->nestedInnerHit('NAME', 'PATH', function (Search $search) {
    $search->termLevel()->term('FIELD', 'VALUE');
})->get();
```

### Individual index and type
To set an individual index or type per query you have two overwrite methods.
```php
Leopard::search()
    ->overwriteIndex('INDEX')
    ->overwriteType('TYPE')
    ->termLevel()
        ->matchAll()
    ->get();
```

## Aggregation
> Bucketing, Metric, Pipeline
```php
use Triadev\Leopard\Facade\Leopard;
use Triadev\Leopard\Business\Dsl\Aggregation;
use Triadev\Leopard\Business\Dsl\Aggregation\Metric;
use Triadev\Leopard\Business\Dsl\Aggregation\Bucketing;
use Triadev\Leopard\Business\Dsl\Aggregation\Pipelie;

Leopard::search()->aggregation(function (Aggregation $aggregation) {
    $aggregation->metric(function (Aggregation\Metric $metric) {
        ...
    });
})->get();

Leopard::search()->aggregation(function (Aggregation $aggregation) {
    $aggregation->bucketing(function (Aggregation\Bucketing $metric) {
        ...
    });
})->get();

Leopard::search()->aggregation(function (Aggregation $aggregation) {
    $aggregation->pipeline(function (Aggregation\Pipeline $metric) {
        ...
    });
})->get();
```

## Suggestions
>term, phrase, completion
```php
use Triadev\Leopard\Facade\Leopard;

Leopard::suggest()->term('NAME', 'TEXT', 'FIELD')->get();
```