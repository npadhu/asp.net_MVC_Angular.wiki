Welcome to the asp.net_MVC_Angular

This is a MVC  .net frame work 4.6 project. The angular app is stored under _**wwwapp/ng-app**_ folder in root. Please configure your settings (look for _wwwwapp_ in the contents below) if you choose to place your app in a different folder.  For .net core projects you can place ng-app directly in the wwwroot folder and remove all references to wwwwapp. 

After creating the a new ASP.net MVC Solution in dev studio, 

1. Add **_typings.json_** to project root folder

       {
        "globalDependencies": {
          "core-js": "registry:dt/core-js#0.0.0+20160602141332",
          "jasmine": "registry:dt/jasmine#2.2.0+20160621224255",
          "jquery": "registry:dt/jquery#1.10.0+20170310222111",
          "node": "registry:dt/node#7.0.0+20170110233017"
        }
      }



2. Add **_tsconfig.json_** to project root folder

        {
          "compileOnSave": true,
          "compilerOptions": {
            "target": "es5",
            "module": "commonjs",
            "moduleResolution": "node",
            "sourceMap": true,
            "emitDecoratorMetadata": true,
            "experimentalDecorators": true,
            "lib": [ "es2015", "dom" ],
            "removeComments": false,
            "noImplicitAny": true,
            "suppressImplicitAnyIndexErrors": true
          },

          "exclude": [
            "node_modules",
            "wwwroot/lib",
            "typings"
          ]

        }



3. Create file **_.bowerrc_** in Project root folder

        {
          "directory": "wwwapp/lib"
        }
  
4. Create **_bower.json_** in Project root folder

        {
          "name": "asp.net",
          "private": true,
          "dependencies": {
            "bootstrap": "3.3.6",
            "jquery": "2.2.0",
            "jquery-validation": "1.14.0",
            "jquery-validation-unobtrusive": "3.2.6"
          }
        }



5. Bower Install  or Restore Packages

6. Add **_Package.json_** to Project root folder

        {
          "version": "1.0.0",
          "name": "asp.net",
          "private": true,
          "scripts": {
            "start": "tsc && concurrently \"tsc -w\" \"lite-server\" ",
            "lite": "lite-server",
            "postinstall": "typings install",
            "tsc": "tsc",
            "tsc:w": "tsc -w",
            "typings": "typings"
          },
          "dependencies": {
            "@angular/common": "~4.0.0",
            "@angular/compiler": "~4.0.0",
            "@angular/core": "~4.0.0",
            "@angular/forms": "~4.0.0",
            "@angular/http": "~4.0.0",
            "@angular/platform-browser": "~4.0.0",
            "@angular/platform-browser-dynamic": "~4.0.0",
            "@angular/router": "~4.0.0",
            "@types/node": "^7.0.13",
            "angular-in-memory-web-api": "~0.3.0",
            "core-js": "2.4.1",
            "reflect-metadata": "0.1.8",
            "rxjs": "5.3.0",
            "spinkit": "1.2.5",
            "systemjs": "0.19.39",
            "typescript": "2.2.1",
            "zone.js": "0.8.5"
          },
          "devDependencies": {
            "@types/core-js": "^0.9.34",
            "concurrently": "3.1.0",
            "gulp": "3.9.1",
            "gulp-concat": "2.6.0",
            "gulp-cssmin": "0.1.7",
            "gulp-environments": "0.1.1",
            "gulp-rimraf": "0.2.0",
            "gulp-uglify": "2.0.0",
            "lite-server": "2.2.2",
            "typescript": "2.2.1",
            "typings": "~2.1.1"
          }
        }

7. Run npm install

8. Add **_gulpfile.js_** to project root folder
            var gulp = require('gulp');

            /// <binding Clean='clean' />
            "use strict";

            var gulp = require("gulp"),
                rimraf = require("rimraf"),
                concat = require("gulp-concat"),
                cssmin = require("gulp-cssmin"),
                uglify = require("gulp-uglify");

            var environments = require('gulp-environments');

            var development = environments.development;
            var production = environments.production;

            var webroot = "./wwwapp/";
            var npmRoot = "./node_modules/";

            var copyPathSrc = [
                npmRoot + (development() ? 'angular2/bundles/angular2.js' : 'angular2/bundles/angular2.min.js'),
                npmRoot + (development() ? 'angular2/bundles/router.js' : 'angular2/bundles/router.min.js'),
                npmRoot + (development() ? 'angular2/bundles/http.js' : 'angular2/bundles/http.min.js'),
                npmRoot + (development() ? 'es6-shim/es6-shim.js' : 'es6-shim/es6-shim.min.js'),
                npmRoot + (development() ? 'rxjs/bundles/Rx.js' : 'rxjs/bundles/Rx.min.js'),
                npmRoot + (development() ? 'systemjs/dist/system.js' : 'systemjs/dist/system.js'),
                npmRoot + (development() ? 'reflect-metadata/reflect.js' : 'reflect-metadata/reflect.js'),
                npmRoot + (development() ? 'zone.js/dist/zone.js' : 'zone.js/dist/zone.min.js')
            ];

            var paths = {
                js: webroot + "js/**/*.js",
                minJs: webroot + "js/**/*.min.js",
                css: webroot + "css/**/*.css",
                minCss: webroot + "css/**/*.min.css",
                concatJsDest: webroot + "js/site.min.js",
                concatCssDest: webroot + "css/site.min.css",
                lib: webroot + "lib",
                npmSrc: npmRoot,
                npmLibs: webroot + "node_modules/",
                cssDir: webroot + "css/",
                angDir: webroot + "app/"
            };

            gulp.task("clean:js", function (cb) {
                rimraf(paths.concatJsDest, cb);
            });

            gulp.task("clean:css", function (cb) {
                rimraf(paths.concatCssDest, cb);
            });

            gulp.task("clean", ["clean:js", "clean:css"]);

            gulp.task("min:js", function () {
                return gulp.src([paths.js, "!" + paths.minJs], { base: "." })
                    .pipe(concat(paths.concatJsDest))
                    .pipe(uglify())
                    .pipe(gulp.dest("."));
            });

            gulp.task("min:css", function () {
                return gulp.src([paths.css, "!" + paths.minCss])
                    .pipe(concat(paths.concatCssDest))
                    .pipe(cssmin())
                    .pipe(gulp.dest("."));
            });

            gulp.task("min", ["min:js", "min:css"]);

            gulp.task('move2lib', function () {
                return gulp.src(copyPathSrc).pipe(gulp.dest(paths.lib));
            });


            gulp.task("copy-deps:systemjs", function () {
                return gulp.src(paths.npmSrc + '/systemjs/**/*.js', { base: paths.npmSrc + '/systemjs/' })
                     .pipe(gulp.dest(paths.npmLibs + '/systemjs/'));
            });
            gulp.task("copy-deps:angular-in-memory-web-api", function () {
                return gulp.src(paths.npmSrc + '/angular-in-memory-web-api/**/*.js', { base: paths.npmSrc + '/angular-in-memory-web-api/' })
                     .pipe(gulp.dest(paths.npmLibs + '/angular-in-memory-web-api/'));
            });

            gulp.task("copy-deps:angular", function () {
                return gulp.src(paths.npmSrc + '/@angular/**/*.js', { base: paths.npmSrc + '/@angular/' })
                     .pipe(gulp.dest(paths.npmLibs + '/@angular/'));
            });

            gulp.task("copy-deps:rxjs", function () {
                return gulp.src(paths.npmSrc + '/rxjs/**/*.js', { base: paths.npmSrc + '/rxjs/' })
                     .pipe(gulp.dest(paths.npmLibs + '/rxjs/'));
            });

            gulp.task("copy-deps:reflect", function () {
                return gulp.src(paths.npmSrc + '/reflect-metadata/*.js', { base: paths.npmSrc + '/reflect-metadata/' })
                     .pipe(gulp.dest(paths.npmLibs + '/reflect-metadata/'));
            });

            gulp.task("copy-deps:zone", function () {
                return gulp.src(paths.npmSrc + '/zone.js/dist/**/*.js', { base: paths.npmSrc + '/zone.js/dist/' })
                     .pipe(gulp.dest(paths.npmLibs + '/zone.js/'));
            });

            gulp.task("copy-deps:corejs", function () {
                return gulp.src(paths.npmSrc + '/core-js/**/*.js', { base: paths.npmSrc + '/core-js/' })
                     .pipe(gulp.dest(paths.npmLibs + '/core-js/'));
            });

            gulp.task("copy-deps:spinkit", function () {
                return gulp.src(paths.npmSrc + '/spinkit/css/**/*.css', { base: paths.npmSrc + '/spinkit/css/' })
                     .pipe(gulp.dest(paths.cssDir));
            });

            gulp.task("copy-html", function () {
                return gulp.src(paths.angDir + '**/*.html', { base: paths.angDir })
                     .pipe(gulp.dest(paths.angDir2));
            });

            //gulp.task("copy-deps", ["copy-deps:rxjs", 'copy-deps:angular2', 'copy-deps:systemjs', 'copy-deps:es6-shim', 'copy-deps:es6-promise', 'copy-deps:reflect', 'copy-deps:zone', 'copy-deps:angular2-pollyfill']);

            gulp.task("copy-deps", ["copy-deps:corejs", "copy-deps:zone", "copy-deps:reflect", "copy-deps:systemjs", "copy-deps:angular", "copy-deps:angular-in-memory-web-api", "copy-deps:rxjs"]);


            gulp.task('default', function () {
                // place code for your default task here
            });


9. Run gulp task "_copy-deps_"

10. Add **_systemjs.config.js_** in Scripts folder

        /**
         * System configuration for Angular samples
         * Adjust as necessary for your application needs.
         */
        (function (global) {
            System.config({
                paths: {
                    // paths serve as alias
                    //'npm:': 'node_modules/'
                    'npm:': 'MVCAngular/wwwapp/node_modules/'
                },
                // map tells the System loader where to look for things
                map: {
                    // The folder where our angular app is 
                    //app: 'ng_app/',
                    app: 'MVCAngular/wwwapp/ng_app/',

                    // angular bundles
                    '@angular/core': 'npm:@angular/core/bundles/core.umd.js',
                    '@angular/common': 'npm:@angular/common/bundles/common.umd.js',
                    '@angular/compiler': 'npm:@angular/compiler/bundles/compiler.umd.js',
                    '@angular/platform-browser': 'npm:@angular/platform-browser/bundles/platform-browser.umd.js',
                    '@angular/platform-browser-dynamic': 'npm:@angular/platform-browser-dynamic/bundles/platform-browser-dynamic.umd.js',
                    '@angular/http': 'npm:@angular/http/bundles/http.umd.js',
                    '@angular/router': 'npm:@angular/router/bundles/router.umd.js',
                    '@angular/forms': 'npm:@angular/forms/bundles/forms.umd.js',

                    // other libraries
                    'rxjs': 'npm:rxjs',
                    'angular-in-memory-web-api': 'npm:angular-in-memory-web-api'
                },
                // packages tells the System loader how to load when no filename and/or no extension
                packages: {
                    app: {
                        main: 'main.js',
                        defaultExtension: 'js'
                    },
                    rxjs: {
                        defaultExtension: 'js'
                    },
                    'angular-in-memory-web-api': {
                        main: 'index.js',
                        defaultExtension: 'js'
                    }
                }
            });
        })(this);


11. Append this to **__ViewStart.cshtml_**

             <!-- Css -->
            <link rel="stylesheet" asp-href-include="~/css/*.min.css" asp-append-version="true">
            <!-- Js -->
            <script src="~/wwwapp/lib/jQuery/dist/jquery.min.js"></script>

            <script src="~/wwwapp/node_modules/systemjs/dist/system.js"></script>
            <script src="~/wwwapp/node_modules/core-js/client/shim.min.js"></script>
            <script src="~/wwwapp/node_modules/zone.js/zone.min.js"></script>
            <script src="~/wwwapp/node_modules/reflect-metadata/reflect.js"></script>


12. Add this to the **__Layout.cshtml_**

* within the _Head_ Section, include

            @*<base href="/">*@
            <script>
                document.write('<base href="' + document.location + '" />');
            </script>

* Towards the end of _Body_ section, include

            <environment names="Development">
                <script src="~/wwwapp/lib/jquery/dist/jquery.js"></script>
                <script src="~/wwwapp/lib/bootstrap/dist/js/bootstrap.js"></script>
                <script src="~/Scripts/site.js" asp-append-version="true"></script>
            </environment>
            <environment names="Staging,Production">
                <script src="https://ajax.aspnetcdn.com/ajax/jquery/jquery-2.2.0.min.js"
                        asp-fallback-src="~/lib/jquery/dist/jquery.min.js"
                        asp-fallback-test="window.jQuery">
                </script>
                <script src="https://ajax.aspnetcdn.com/ajax/bootstrap/3.3.6/bootstrap.min.js"
                        asp-fallback-src="~/wwwapp/lib/bootstrap/dist/js/bootstrap.min.js"
                        asp-fallback-test="window.jQuery && window.jQuery.fn && window.jQuery.fn.modal">
                </script>
                <script src="~/Scripts/site.min.js" asp-append-version="true"></script>
            </environment>


Steps 13 and 14 if Visual Studio added these files to your project and references them  in _Layout.cshtml

13. Add **_site.js_** in Scripts folder
14. Add **_site.min.js_** to scripts folder.

The web site is configured (systemjs.config.js) to be hosted in MVCAngular folder of IIS. When you change the hosted environment update systemjs.config.js contents to reflect yours.


