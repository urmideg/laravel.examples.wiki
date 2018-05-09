## Основы Bootstrap 4
Документация: [EN](https://getbootstrap.com/docs/4.1/getting-started/introduction/) [RU](http://bootstrap-4.ru/docs/4.0/getting-started/introduction/) 
### Контейнеры
```html
<div class="container">
  <!-- Content here -->
</div>
```
```html
<div class="container-fluid">
  <!-- Content here -->
</div>
```
### Система сеток
```html
<div class="container">
  <div class="row">
    <div class="col-md">
      Одна из трёх колонок
    </div>
    <div class="col-md">
      Одна из трёх колонок
    </div>
    <div class="col-md">
      Одна из трёх колонок
    </div>
  </div>
</div>
```
```html
<div class="container">
  <div class="row">
    <div class="col-md-4">.col-md-4</div>
    <div class="col-md-4 offset-md-4">.col-md-4 .offset-md-4</div>
  </div>
</div>
```
### Дополнительные возможности
См. [компоненты](http://bootstrap-4.ru/docs/4.0/components/alerts/)