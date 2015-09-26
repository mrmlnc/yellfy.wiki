# Как использовать Babel

Если вы ранее выполняли [инструкцию по настройке browserify](...) и решили вернуться к использованию babel, то:

#### Удаление зависимостей

```
$ npm rm -D grunt-browserify babelify
```

#### Установка зависимостей

```
$ npm i -D grunt-babel
```

#### Настройки плагина

Далее перейдите в директорию `grunt/tasks/` и удалите файл `browserify`. После этого создайте в этой же директории файл `babel.js` со следующим содержимым:

```js
module.exports = {
  options: {
    loose: 'all'
  },
  main: {
    files: {
      'build/scripts/scripts.bundle.js': 'build/scripts/scripts.bundle.es6.js'
    }
  }
};
```

#### Настройка задач

Перейдите к файлу `grunt/tasks/scripts.js` и удалите из массива задачу `browserify`. После этого добавьте туда задачу `babel`. В итоге массив должен иметь вид:

```js
[
  'xo',
  'concat',
  'babel'
]
```
