You must follow a few simple steps in the file `gulp/tasks/styles.js` or create a new task by using [the instruction](https://github.com/mrmlnc/yellfy/wiki/how-to-write-tasks).

### Step 0

Open the file `gulp/tasks/styles.js`.

### Step 1

Replace dependencies:

```js
const $ = use(
  'chalk',
  'slash',
  'gulp-sourcemaps',
  'gulp-less',           // <------ This on `gulp-sass`
  'less-plugin-glob',    // <------ This on `gulp-sass-glob`
  'gulp-postcss',
  'autoprefixer'
);
```

Install new dependencies:

```
$ npm i -D gulp-sass gulp-sass-glob
```

### Step 2

Replace the current plugins tasks on new plugins:

```
function task() {
  return $.gulp.src('app/styles/less/styles.less')
    .pipe($.sourcemaps.init())
    .pipe($.sassGlob())
    .pipe($.sass())
    .pipe($.postcss([
      $.autoprefixer({ browsers: autoprefixerConfig })
    ]))
    .pipe($.sourcemaps.write('.'))
    .pipe($.gulp.dest('build/styles'));
}
```

### Step 3

Delete or write your own error handler for plugin, for example:

```js
function sassErrorHandler(err) {
  err.message.split('\n').forEach((line) => {
    console.log($.chalk.red('>> ') + line);
  });

  this.emit('end');
}
```

Add an error handler to the plugin:

```js
.pipe($.sass().on('error', sassErrorHandler))
```