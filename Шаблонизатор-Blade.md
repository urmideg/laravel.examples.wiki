

Документация: [EN](https://laravel.com/docs/5.6/blade) [RU](http://laravel.su/docs/5.4/blade)

## Макет страницы
### Определение макета страницы
> Хранится в resources\views\layouts\app.blade.php
```blade
<!DOCTYPE html>
<html lang="{{ app()->getLocale() }}">

<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <!-- CSRF Token -->
    <meta name="csrf-token" content="{{ csrf_token() }}">

    <title>{{ config('app.name', 'Laravel') }} - @yield('title')</title>

    <!-- Scripts -->
    <script src="{{ asset('js/app.js') }}" defer></script>

    <!-- Styles -->
    <link href="{{ asset('css/app.css') }}" rel="stylesheet">
</head>

<body>
    <div id="app" class="container-fluid">
        <div class="row">
            <div class="col-md">
                @section('sidebar')
                    Основная боковая панель
                @show
            </div>
            <div class="col-md">
                @yield('content')
            </div>
        </div>
    </div>
</body>

</html>
```
### Наследование макета страницы
```blade
@extends('layouts.app')
```
### Внедрение содержимого в секцию макета
```blade
@section('title', 'Page Title')
```
```blade
@section('sidebar')
    @parent

    <p>Это дополнение к основной боковой панели</p>
@endsection
```
```blade
@section('content')

    <p>Содержимое</p>

@endsection
```



## Компоненты и слоты

### Определение компонента
> Хранится в /resources/views/components/alert.blade.php
```blade
<div class="alert alert-danger">
  {{ $slot }}
</div>
```
### Использование компонента
```blade
@component('components.alert')
    <strong>Внимание!</strong> Ошибка выполнения!
@endcomponent
```
### Определение компонента с несколькими слотами
> Хранится в /resources/views/components/warning.blade.php
```blade
<div class="alert alert-warning">
  <h4 class="alert-heading">{{ $title }}</h4>

  {{ $slot }}
</div>
```
### Использование компонента с несколькими слотами
```blade
@component('components.warning')
    @slot('title')
        Внимание!
    @endslot

    Недостаточно прав для доступа к ресурсу!
@endcomponent
```
### Передача дополнительных параметов 

```blade
<div class="alert {{ $type }}">
  {{ $slot }}
</div>
```

```blade
@component('components.alert', ['type' => 'alert-danger'])
    <strong>Внимание!</strong> Ошибка выполнения!
@endcomponent
```



## Отображение данных

```php
view('view.name', ['variable' => 'value'])
```

```blade
{{ $variable }}
```
### Вывод неэкранированных данных
```blade
{!! $variable !!}
```



## Включение подшаблонов

```blade
@include('view.name', ['some' => 'data'])
```

```blade
@includeIf('view.name', ['some' => 'data'])
```

```blade
@includeWhen($boolean, 'view.name', ['some' => 'data'])
```

```blade
@includeFirst(['custom.admin', 'admin'], ['some' => 'data'])
```



## Использование представления для коллекций

```blade
@each('view.name', $jobs, 'job')
```

```blade
@each('view.name', $jobs, 'job', 'view.empty')
```



## Управляющие конструкции

### Конструкции if и ее дополнения

```blade
@if (count($records) === 1)
    I have one record!
@elseif (count($records) > 1)
    I have multiple records!
@else
    I don't have any records!
@endif
```

```blade
@unless (Auth::check())
    You are not signed in.
@endunless
```
#### Проверка на существование
```blade
@isset($records)
    // $records определена и не равна null...
@endisset
```
#### Проверка на пустоту
```blade
@empty($records)
    // $records не "пустая"...
@endempty
```
#### Проверка авторизации
```blade
@auth
    // Пользователь авторизован ...
@endauth
```

```blade
@guest
    // Пользователь не авторизован...
@endguest
```
#### Проверка содержимого секции
```blade
@hasSection('navigation')
    <div class="pull-right">
        @yield('navigation')
    </div>

    <div class="clearfix"></div>
@endif
```

### Конструкция switch

```blade
@switch($i)
    @case(1)
        First case...
        @break

    @case(2)
        Second case...
        @break

    @default
        Default case...
@endswitch
```



## Циклы
### Оператор цикла while

```blade
@while (true)
    <p>Этот цикл будет длиться вечно.</p>
@endwhile
```



### Оператор цикла for

```blade
@for ($i = 0; $i < 10; $i++)
    Текущее значение: {{ $i }}
@endfor
```



### Оператор цикла foreach

```blade
@foreach ($users as $user)
    <p>Это пользователь {{ $user->id }}</p>
@endforeach
```

```blade
@foreach ($users as $key => $user)
    <p>{{ $key }}. пользователь {{ $user->name }}</p>
@endforeach
```



### Оператор цикла forelse

```blade
@forelse ($users as $user)
    <li>{{ $user->name }}</li>
@empty
    <p>Нет пользователей</p>
@endforelse
```



### Операторы передачи управления

```blade
@foreach ($users as $user)
    @if ($user->type == 1)
        @continue
    @endif

    <li>{{ $user->name }}</li>

    @if ($user->number == 5)
        @break
    @endif
@endforeach
```

```blade
@foreach ($users as $user)
    @continue($user->type == 1)

    <li>{{ $user->name }}</li>

    @break($user->number == 5)
@endforeach
```



### Использование переменной цикла

```blade
@foreach ($users as $user)
    @if ($loop->first)
        Это первая итерация.
    @endif

    @if ($loop->last)
        Это последняя итерация.
    @endif

    <p>Это пользователь {{ $user->id }}</p>
@endforeach
```

```blade
@foreach ($users as $user)
    @foreach ($user->posts as $post)
        @if ($loop->parent->first)
            Это первая итерация родительского цикла.
        @endif
    @endforeach
@endforeach
```

| СВОЙСТВО           | ОПИСАНИЕ                                                   |
| ------------------ | ---------------------------------------------------------- |
| `$loop->index`     | Индекс текущей итерации цикла (начинается с 0).            |
| `$loop->iteration` | Текущая итерация цикла (начинается с 1).                   |
| `$loop->remaining` | Число оставшихся итераций цикла.                           |
| `$loop->count`     | Общее число элементов итерируемого массива.                |
| `$loop->first`     | Первая ли это итерация цикла.                              |
| `$loop->last`      | Последняя ли это итерация цикла.                           |
| `$loop->depth`     | Уровень вложенности текущего цикла.                        |
| `$loop->parent`    | Переменная loop родительского цикла, для вложенного цикла. |

## Комментарии

```blade
{{-- Этого комментария не будет в итоговом HTML --}}
```

