#### DefaultConfig

```JS
{
   input : {
       paths : [ ],
       recursive : false,
       fileFilter : new RegExp('\.raml$'),
       templateFile : './templates/index.njk',
       contentFilter : null
   },
   output : {
       type : this.OutputType.ReturnOnly,
       file : {
           splitting : this.FileSplitting.AllInOne,
           path : null,
           extension : '.md'
       },
       contentFilter : item => item.replace(/\n{3,}/g, "\n\n")
   }
}
```
