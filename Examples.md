# Example 1. Tap into the Gulp pipe and console log the string of what's being passed through

    const tap = require('gulp-tap')
    const util = require('gulp-util')

    .pipe(tap(function (file, t) {
      util.log(file.contents.toString())
    }))

