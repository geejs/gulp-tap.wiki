# Example 1. Have a look into what's being passed through the pipeline

Tap into the Gulp pipeline and `console.log` the string of what's being passed through

    const tap = require('gulp-tap')
    const util = require('gulp-util')

    .pipe(tap(function (file, t) {
      util.log(file.contents.toString())
    }))

# Example 2. Run your own functions on a pipeline contents, as string

Tap into Gulp pipeline, convert Buffer to string, perform operations on it and replace the stream with the new results.

    const tap = require('gulp-tap')
    const util = require('gulp-util')

    .pipe(tap(function (file) {
      file.contents = Buffer.from(yourFunction(file.contents.toString()))
    }))

A `yourFunction` could be any function that reads string and outputs string. For example it could replace all occurrences of string `zzz` with `yyy`:

    function yourFunction (input) {
      return input.replace(/zzz/g, 'yyy')
    }
