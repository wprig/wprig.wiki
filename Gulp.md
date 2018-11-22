WP Rig uses a [Gulp 4](https://gulpjs.com/) build process to generate and optimize the code for the theme. All development is done in the `wp-rig` development theme. Feel free to edit any `.php` files. Asset files (CSS, JavaScript and images) are processed by gulp. You should only edit the source asset files in the following locations:
- CSS: `assets/css/src`
- JavaScript: `assets/js/src`
- images: `assets/images/src`

## JavaScript
JavaScript source files are transpiled with [Babel](https://babeljs.io/) and CSS source files are transpiled with [PostCSS](https://postcss.org/) so that you may use modern JavaScript and CSS without worrying about browser support.

Additionally, JavaScript files are automatically linted using [ESLint](https://eslint.org/) in accordance with [WordPress Coding Standards](https://make.wordpress.org/core/handbook/best-practices/coding-standards/).

## CSS
CSS files are processed with [PostCSS](https://postcss.org/) and linted with [stylelint](https://stylelint.io/) in accordance with [WordPress Coding Standards](https://make.wordpress.org/core/handbook/best-practices/coding-standards/).

## PHP
PHP files are automatically linted using [PHP CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer) in accordance with [WordPress Coding Standards](https://make.wordpress.org/core/handbook/best-practices/coding-standards/). To take full advantage of this setup, configure your code editor / IDE to automatically test for the WordPress Coding Standards.

Details on how to enable PHPCS in VS Code can be found in the [WP Rig Wiki](https://github.com/wprig/wprig/wiki/Enabling-PHPCodeSniffer-(PHPCS)-in-VS-Code). More details on how to work with PHPCS and WordPress Coding Standards can be found at the [WordPress Coding Standards Wiki](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards/wiki). `composer run-phpcs` runs PHPCS locally.

# Running other `gulp` tasks
gulp tasks not specifically mapped to an npm script can still be run using the format `npm run gulp -- <task_name>`, replacing `<task_name>` with the actual gulp task name. For example, `npm run gulp -- images` will run the image task.

Available gulp tasks suitable to be run independently are:
- `images`
- `php`
- `sassStyles`
- `scripts`
- `styles`
- `translate`
