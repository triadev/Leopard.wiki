Zu jedem Eloquent Model muss ein entsprechendes Mapping in Elasticsearch bestehen, welches definiert, wie die zu speichernden Daten suchbar sind.

## Generate mapping file
Als Basis für Mapping-Files wird die stub-Datei ```default.stub``` genutzt. "DefaultClass" und "DefaultModel" werden durch die entsprechenden Parameter des Commands ersetzt.
>php artisan triadev:mapping:make {mapping} {--model=}

## DSL for mappings
Leopard nutzt als Basis das Package [laravel-elasticsearch-mapping](https://github.com/triadev/laravel-elasticsearch-mapping). Details zur DSL findest du unter [Usage](https://github.com/triadev/laravel-elasticsearch-mapping?#usage) in der [Readme](https://github.com/triadev/laravel-elasticsearch-mapping) des Package.

### Example
```php
use Triadev\Leopard\Business\Mapping\Mapping;
use Triadev\Es\Mapping\Facade\ElasticMapping;
use Triadev\Es\Mapping\Mapping\Blueprint;

class DefaultClass extends Mapping
{
    public function model(): string
    {
        return DefaultModel::class;
    }
    
    public function map()
    {
        ElasticMapping::map(function (Blueprint $blueprint) {
            // fluent syntax
            $blueprint->keyword('EXAMPLE')->boost(5);

            // attributes array syntax
            $blueprint->keyword('EXAMPLE', [
                'boost' => 5
            ]);

            // settings are used when creating a new index
            $blueprint->settings([
                'index' => [
                    'number_of_replicas' => 10,
                    'number_of_shards' => 12,
                    'refresh_interval' => '30s'
                ]
            ]);
        }, $this->getDocumentIndex(), $this->getDocumentType());
    }
}
```

## Migration
Die Migration der Mapping-Files kann mithilfe dieses Artisan-Commands gestartet werden. Die optionalen Parameter index und type überschreiben dabei die Default-Werte des Eloquent-Models. Sobald eine Migration erfolgreich durchgeführt wurde, wird sie in einer Migrations-Historie abgelegt, sodass diese nur einmal durchlaufen werden kann.
>php artisan triadev:mapping:migrate {--index=} {--type=}

## Rollback
Der Rollback-Command löscht eine bestimmte Anzahl von Steps aus der Migrations-Historie, sodass diese Steps nochmal durchlaufen werden können. Er führt *KEINEN* Rollback das Mappings durch.
>php artisan triadv:mapping:rollback {--steps=}