# Structure

    app/
	├── styles/
	│   ├── vendor/
	│   ├── common/
	│   ├── library/
	│   ├── modules/
	│   ├── partials/
	│   └── scaffolding.less
	│
	├── scripts/
	│   └── vendor/
	│
	├── images/
	│   └── touch/
	│       ├── apple-touch-icon.png
	│       ├── icon-196x196.png
	│       └── ms-touch-icon-144x144.png
	│
	└── fonts/

# Description

## Styles

* `styles/` - the directory that contains the styles files.
* `styles/scaffolding.less` - the entry point of all `.less` files. This file should contain only connect (`@import`) other style files.
* `styles/common/` - the directory containing `.less` files variables.
* `styles/library/` - the directory containing used during the development of the library.
* `styles/modules/` - the directory that contains the styles modules (typography, buttons, forms). The main idea of the directory is the structuring styles by type [bootstrap](http://getbootstrap.com/components/components).
* `styles/partials/` - the directory that contains the styles of the fragments of the page (header, navigation, main, footer etc).
* `styles/vendor/` - the directory containing the libraries supplied by third-party developers.

## Scripts

* `scripts/` - the directory containing the scripts files.
* `scripts/vendor/`  - the directory containing the libraries supplied by third-party developers.

## Images

* `images/` - the directory that contains the image files.
* `images/touch/` - the directory that contains icons for mobile devices.
 
## Fonts

* `fonts/` - the directory containing the fonts files.