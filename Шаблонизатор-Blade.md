Документация: [EN](https://laravel.com/docs/5.6/blade) [RU](http://laravel.su/docs/5.4/blade)
## Определение макета страницы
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

    <title>{{ config('app.name', 'Laravel') }}</title>

    <!-- Scripts -->
    <script src="{{ asset('js/app.js') }}" defer></script>

    <!-- Fonts -->
    <link rel="dns-prefetch" href="https://fonts.gstatic.com">
    <link href="https://fonts.googleapis.com/css?family=Open+Sans" rel="stylesheet" type="text/css">

    <!-- Styles -->
    <link href="{{ asset('css/app.css') }}" rel="stylesheet">
</head>

<body>
    <div id="app" class="container-fluid">
        <div class="row">
            <div class="col-md">
                @yield('content')
            </div>
        </div>
    </div>
</body>

</html>
```
## Наследование макета страницы
```blade
@extends('layouts.app')
```
## Внедрение содержимого в секцию макета
```blade
@section('content')

    <!-- Содержимое шаблона -->

@endsection
```
## Компоненты и слоты
## Отображение данных
## Включение подшаблонов
## Использование представления для коллекций
## Управляющие конструкции
### Конструкции if и ее дополнения
### Конструкция switch
## Циклы
### Оператор цикла while
### Оператор цикла for
### Оператор цикла foreach
### Оператор цикла forelse
### Операторы передачи управления
### Использование переменной цикла
## Комментарии