Leopard bietet für Elasticsearch eine Abfragesprache an, die Eloquent-Models als Basis nutzt. Mithilfe dieser Models können Dokumente durchsucht werden.

Leopard nutzt als Basis das Package [laravel-elasticsearch-dsl](https://github.com/triadev/laravel-elasticsearch-dsl). Details zur DSL findest du unter [Usage](https://github.com/triadev/laravel-elasticsearch-dsl?#Usage) in der [Readme](https://github.com/triadev/laravel-elasticsearch-dsl) des Package.

## Implementation
Jeder [Search](#Search) oder [Suggestions](#Suggestions) Aufruf wird an die Facade des Package weitergeleitet.
>Triadev\Es\Dsl\Facade\ElasticDsl;

**Ausnahme**<br />
Die Funktion ```get()``` des Package wird durch Leopard überschrieben, sodass ein Eloquent-Filler vor der Ausgabe des SearchResult platziert werden kann.

## Facade
[Search](#Search) und [Suggestions](#Suggestions) werden mithilfe der Leopard-Facade aufgerufen:
>Triadev\Leopard\Facade\Leopard;

### Search
```php
Leopard::search()->...->get();
```

### Suggestions
```php
Leopard::suggest()->...->get();
```