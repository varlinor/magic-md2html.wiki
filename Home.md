# Info Publish

## user guide for 5 minutes 
1. write a template with these tags:`{{meta}}`,`{{author}}`,`{{cssHref}}`,`{{title}}`,`{{content}}`,`{{extraScript}}`,`{{footer}}`
2. write a md file, perhaps you need two custom tags: `<ToC>`, `<tag label="some,keywords,separated,by,comma">`
3. link a online css url or write it yourself, online css your can find them on github.[some example](https://sindresorhus.com/github-markdown-css/github-markdown.css)
4. install `magic-md2html` to your project. [refer to npm](https://www.npmjs.com/package/magic-md2html)
5. set options and run it by gulp or something else.
```
const gulp=require('gulp'),
    rename=require('gulp-rename'),
    maginMd2Html=require('magic-md2html'),
gulp.task('test',()=>
        gulp.src('./docs/**/*.md')
            .pipe(maginMd2Html({
                debugMode:false,
                buildTemplate:false,
                enableToC:true,
                templatePath:'./template.html',  //  contains css link
                releasePath:'./dist/',
                metaInfo:{
                    author:'your name',
                    copyright:'your copyright © '
                }
            }))
            .pipe(rename({
                extname: ".html"
            }))
            .pipe(gulp.dest(config.ReleaseDir))
    );
```


## change log

### v1.0.2
* add debugMode
* replace empty template tags(like `{{footer}}`) to `''`
* modify Toc and label-tag structure
* fixed some bugs([#2](https://github.com/varlinor/magic-md2html/issues/2))

### v1.0.1
* fixed some bugs
* add `readme.md`

### v1.0.0
initial publish

## release
[publish url](https://www.npmjs.com/package/magic-md2html)
