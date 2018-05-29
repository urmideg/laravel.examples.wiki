Документация: [EN](https://laravel.com/docs/5.6/database-testing#writing-factories)

## Создание фабрики

```php
php artisan make:factory PostFactory
```

```php
php artisan make:factory PostFactory --model=Post
```
### Определение фабрики
>[Faker](https://github.com/fzaninotto/Faker) - это библиотека с открытым исходным кодом, созданная Франсуа Занинотто, которая генерирует данные искусственного наполнителя для приложения и его потребностей в тестировании.
```php
use Faker\Generator as Faker;

$factory->define(App\Post::class, function (Faker $faker) {
    return [
        'title' => $faker->unique()->sentence(3, true),
        'content' => $faker->realText,
        'author' => $faker->name,
    ];
});
```

```php
use Faker\Generator as Faker;

$factory->define(App\User::class, function (Faker $faker) {
    return [
        'name' => $faker->name,
        'email' => $faker->unique()->safeEmail,
        'password' => bcrypt('secret'),
        'remember_token' => str_random(10),
    ];
});
```
### Отношения и использование анонимных функций 
```php
$factory->define(App\Post::class, function ($faker) {
    return [
        'title' => $faker->title,
        'content' => $faker->paragraph,
        'user_id' => function () {
            return factory(App\User::class)->create()->id;
        }
    ];
});
```

```php
$factory->define(App\Post::class, function ($faker) {
    return [
        'title' => $faker->title,
        'content' => $faker->paragraph,
        'user_id' => function () {
            return factory(App\User::class)->create()->id;
        },
        'user_type' => function (array $post) {
            return App\User::find($post['user_id'])->type;
        }
    ];
});
```

## Состояние фабрики

```php
$factory->state(App\User::class, 'delinquent', [
    'account_status' => 'delinquent',
]);
```

```php
$factory->state(App\User::class, 'address', function ($faker) {
    return [
        'address' => $faker->address,
    ];
});
```

## Использование фабрик

```php
factory(App\User::class, 50)->create();
```


## Применение состояний фабрик

```php
factory(App\User::class, 5)->states('delinquent')->create();  
```

```php
factory(App\User::class, 3)->states('address', 'delinquent')->create();
```

