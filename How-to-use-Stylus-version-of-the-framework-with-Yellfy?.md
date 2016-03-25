You must follow a few simple steps in the file `gulp/tasks/styles.js` or create a new task by using [the instruction](https://github.com/mrmlnc/yellfy/wiki/how-to-write-tasks).

### Step 0

Copy the Stylus version of the CSS framework into your project from the repository [yellfy-styles](https://github.com/mrmlnc/yellfy-styles).

### Step 1

Replace dependencies:

```js
const $ = use(
  'chalk',
  'slash',
  'gulp-sourcemaps',
  'gulp-less',           // <------ This on `gulp-stylus`
  'less-plugin-glob',    // <------ Remove this line
  'gulp-postcss',
  'autoprefixer'
);
```

Install new dependencies:

```
$ npm i -D gulp-stylus
```

### Step 2

Replace the current plugins tasks on new plugins and the path to the file:

```js
function task() {
  return $.gulp.src('app/styles/stylus/styles.styl') // <---- This
    .pipe($.sourcemaps.init())
    .pipe($.sass())                                // <---- This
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
function stylusErrorHandler(err) {
  err.message.split('\n').forEach((line) => {
    console.log($.chalk.red('>> ') + line);
  });

  this.emit('end');
}
```

Add an error handler to the plugin:

```js
.pipe($.stylus().on('error', stylusErrorHandler))
```