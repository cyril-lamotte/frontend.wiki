
> Exemple opérationel : https://github.com/cyril-lamotte/base/blob/master/gulpfile.js



## Générer le zip du dossier

> Nécessite `project.namespace`

```js
// Build Zip.
gulp.task('archive', function () {

  var now = new Date(),
      date = now.getFullYear() + '-' + ('0' + (now.getMonth() + 1)).slice(-2) + '-' + ('0' + now.getDate()).slice(-2) + '__' + ('0' + (now.getHours())).slice(-2) + 'h' + ('0' + (now.getMinutes())).slice(-2),
      zipName = date + '__' + project.namespace + '.zip';

  gutil.log(zipName);

  return gulp.src(['./**/', '!./node_modules/**', '!./node_modules'])
    .pipe($.zip(zipName))
    .pipe(gulp.dest('./'));
});
```

```
gulp archive
```