If necessary, you can change the following settings without much effort:

## Directories

In the file `Gruntfile.js` there are two variables:

    module.exports = function(grunt) {
    
      grunt.initConfig({
        pkg: grunt.file.readJSON('package.json'),
    
        appDir: 'app',
        buildDir: 'build',

Variable `appDir` is responsible for the application directory.
Variable `buildDir` is responsible for the catalogue of the assembled application.

## Browser vendor prefixes

    /*
     *---------------------------------------------------------------
     * BROWSER VENDOR PREFIXES
     *---------------------------------------------------------------
     *
     * This variable must contain the array of supported browser versions.
     */
    var vendor_prefix = [
      'ie >= 9',
      'ie_mob >= 10',
      'ff >= 30',
      'chrome >= 30',
      'safari >= 7',
      'opera >= 21',
      'ios >= 7',
      'android >= 4.2',
      'bb >= 10'
    ];

Browsers names (case insensitive):

* `Android` for old Android stock browser.
* `BlackBerry` or `bb` for Blackberry browser.
* `Chrome` for Google Chrome.
* `Firefox` or `ff` for Mozilla Firefox.
* `Explorer` or `ie` for Internet Explorer.
* `iOS` or `ios_saf` for iOS Safari.
* `Opera` for Opera.
* `Safari` for desktop Safari.
* `OperaMobile` or `op_mob` for Opera Mobile.
* `OperaMini` or `op_mini` for Opera Mini.
* `ChromeAndroid` or `and_chr` for Chrome for Android
  (mostly same as common `Chrome`).
* `FirefoxAndroid` or `and_ff` for Firefox for Android.
* `ExplorerMobile` or `ie_mob` for Internet Explorer Mobile.

For more information on supported browsers can be found [here](https://github.com/postcss/autoprefixer#browsers).

## CSSComb

    {
      "always-semicolon": true,
      "block-indent": 2,
      "color-case": "lower",
      ...
    }

In the application folder there is a file `.csscomb.json`, containing the rules for sorting css properties. You can create your own rules [here](http://csscomb.com/config).

## CSSLint

    {
      "adjoining-classes"          : false,
      "box-sizing"                 : false,
      "box-model"                  : false,
      ...
    }

In the applications folder there is a file `.csslintrc`, containing rules for checking the cascading style sheets.

For the current csslint version, these rules are available:

* important
* adjoining-classes
* known-properties
* box-sizing
* box-model
* overqualified-elements
* display-property-grouping
* bulletproof-font-face
* compatible-vendor-prefixes
* regex-selectors
* errors
* duplicate-background-images
* duplicate-properties
* empty-rules
* selector-max-approaching
* gradients
* fallback-colors
* font-sizes
* font-faces
* floats
* star-property-hack
* outline-none
* import
* ids
* underscore-property-hack
* rules-count
* qualified-headings
* selector-max
* shorthand
* text-indent
* unique-headings
* universal-selector
* unqualified-attributes
* vendor-prefix
* zero-units

[Here](https://github.com/CSSLint/csslint/wiki/Rules) you can find a description of all rules.

## JSHint

    {
      "bitwise"   : true,
      "camelcase" : true,
      "curly"     : true,
      ...
    }

In the applications folder there is a file `.jshintrc`, containing validation rules scripts project. Complete list of all configuration options JSHint can be found [here](http://www.jshint.com/docs/options/).

## JSCS

    {
      "disallowEmptyBlocks": true,
      "disallowKeywords": ["with"],
      "disallowMixedSpacesAndTabs": true,
      ...
    }

JSCS is a code style checker. You can configure jscs for your project in detail using over 60 validation rules, including presets from popular style guides like jQuery.

[Here](https://github.com/jscs-dev/node-jscs) you can find a description of all rules.

## EditorConfig

    [*]
    indent_style = space
    indent_size = 2
    ...

EditorConfig helps developers define and maintain consistent coding styles between different editors and IDEs. The EditorConfig project consists of a file format for defining coding styles and a collection of text editor plugins that enable editors to read the file format and adhere to defined styles. EditorConfig files are easily readable and they work nicely with version control systems.

Complete information on configuring and necessary plug-ins you can find [here.](http://editorconfig.org/)