# gulp

## Standard tasks

### Config

``` javascript
const config = {
    srcDir: './src/',
    vendorDir: './vendor/',
    distDir: './dist/',
    targetDir: '<TODO: fillMe>'
};
```

### imports

``` javascript
const fs = require('fs');
const path = require('path');
const httpProxy = require('http-proxy');

const g = {
    gzip: require('gulp-gzip'),
    htmlmin: require('gulp-htmlmin'),
    sass: require('gulp-sass'),
    cleanCSS: require('gulp-clean-css'),
    sourcemaps: require('gulp-sourcemaps'),
    terser: require('gulp-terser'),
    pipeline: require('readable-stream').pipeline,
    clean: require('gulp-clean'),
    concat: require('gulp-concat'),
    mergeStream: require('merge-stream'),
    manifest: require('gulp-manifest3'),
    plumber: require('gulp-plumber')
};
g.sass.compiler = require('node-sass');

const util = {
    browserSync: require('browser-sync'),
    readDir: require('recursive-readdir'),
    mimeTypes: require('mime-types')
};

const server = util.browserSync.create();
```

### html

``` javascript
function htmlTask() {
    return g.pipeline(
        src(path.posix.join(config.srcDir, '*.html')),
        g.plumber(),
        dest(config.distDir),
        g.htmlmin({collapseWhitespace: true}),
        g.gzip({gzipOptions: {level: 9}}),
        dest(config.distDir)
    );
}
```

### js-app

``` javascript
function jsTask() {
    return g.pipeline(
        src(path.posix.join(config.srcDir, '*.js')),
        g.plumber(),
        g.concat('app.js'),
        dest(config.distDir),
        g.sourcemaps.init(),
        g.terser(),
        g.gzip({gzipOptions: {level: 9}}),
        g.sourcemaps.write('.'),
        dest(config.distDir));
}

```

### scss-app

``` javascript
function cssTask() {
    return g.pipeline(
        src(path.posix.join(config.srcDir, '*.scss')),
        g.plumber(),
        g.sourcemaps.init(),
        g.sass().on('error', g.sass.logError),
        g.concat('app.css'),
        dest(config.distDir),
        g.cleanCSS({compatibility: 'ie8'}),
        g.gzip({gzipOptions: {level: 9}}),
        g.sourcemaps.write('.'),
        dest(config.distDir));
}

```
### js-vendor

``` javascript
function vendorJsTask() {
    return g.pipeline(
        src(path.posix.join(config.vendorDir, '*.js')),
        g.plumber(),
        g.sourcemaps.init(),
        g.concat('vendor.js'),
        dest(config.distDir),
        g.terser(),
        g.gzip({gzipOptions: {level: 9}}),
        g.sourcemaps.write('.'),
        dest(config.distDir)
    );
}
```

### css-vendor

``` javascript
function vendorCssTask() {
    return g.pipeline(
        src(path.posix.join(config.vendorDir, '*.css')),
        g.plumber(),
        g.sourcemaps.init(),
        g.concat('vendor.css'),
        dest(config.distDir),
        g.cleanCSS({compatibility: 'ie8'}),
        g.gzip({gzipOptions: {level: 9}}),
        g.sourcemaps.write('.'),
        dest(config.distDir));
}
```

### copy

``` javascript
function copyTask() {
    return g.pipeline(
        src([path.posix.join(config.distDir, '*.html.gz'),
            path.posix.join(config.distDir, '*.css.gz'),
            path.posix.join(config.distDir, '*.js.gz'),
            path.posix.join(config.distDir, 'appcache.manifest')
        ]),
        g.plumber(),
        dest(config.targetDir));
}

```

### clean
``` javascript
function cleanDistTask() {
    return g.pipeline(
        src(path.posix.join(config.distDir, '**/*'), {read: false, allowEmpty: true}),
        g.plumber(),
        g.clean());
}

function cleanTargetTask() {
    return g.pipeline(
        src(config.targetDir, {read: false, allowEmpty: true}),
        g.plumber(),
        g.clean({force: true}));
}
```

### PWA

``` javascript
function pwaTask() {
    return g.pipeline(
        src([path.posix.join(config.distDir, '*.html'), path.posix.join(config.distDir, '*.js'), path.posix.join(config.distDir, '*.css')], {base: config.distDir}),
        g.manifest({hash: true, preferOnline: false, network: ['*'], filename: 'appcache.manifest'}),
        dest(config.distDir)
    );
}
```

### develop

``` javascript
function reloadTask(cb) {
    server.reload();
    cb();
}

function watchTask() {
    let options = {
        server: {
            baseDir: config.distDir,
        }
    };

    let arguments = require('commander').option('-p --proxy <target>', 'backend').parse(process.argv);
    console.log("args", arguments.opts());

    if (arguments.proxy) {
        console.log("Start WS proxy @ ", arguments.proxy);
        httpProxy.createServer({
            target: arguments.proxy,
            ws: true
        }).listen(81);
    }

    server.init(options);
    watch(path.posix.join(config.srcDir, '*.html'), series(htmlTask, pwaTask, copyTask, reloadTask));
    watch(path.posix.join(config.srcDir, '*.js'), series(jsTask, pwaTask, copyTask, reloadTask));
    watch(path.posix.join(config.srcDir, '*.scss'), series(cssTask, pwaTask, copyTask, reloadTask));
    watch(path.posix.join(config.vendorDir, '*.js'), series(vendorJsTask, pwaTask, copyTask, reloadTask));
    watch(path.posix.join(config.vendorDir, '*.css'), series(vendorCssTask, pwaTask, copyTask, reloadTask));
}
```

### exports

``` javascript
exports.cleanDist = cleanDistTask;
exports.cleanTarget = cleanTargetTask;
exports.clean = parallel(cleanDistTask, cleanTargetTask);
exports.html = htmlTask;
exports.css = cssTask;
exports.vcss = vendorCssTask;
exports.js = jsTask;
exports.vjsc = vendorJsTask;
exports.copy = copyTask;
exports.pwa = pwaTask;
exports.watch = watchTask;
exports.build = series(parallel(cleanDistTask, cleanTargetTask), parallel(jsTask, htmlTask, cssTask, vendorCssTask, vendorJsTask), pwaTask, copyTask);

exports.default = exports.build;
exports.develop = series(exports.build, watchTask);
```
