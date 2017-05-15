## Members

<dl>
<dt><a href="#DefaultConfig">DefaultConfig</a></dt>
<dd><p>Defines a default configuration with all possible configuration options.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#render">render(config)</a> ⇒ <code>Promise</code></dt>
<dd><p>Parses and renders RAML service definitions. Depending on the provided configuration, this method will send its
output to different locations.</p>
</dd>
<dt><a href="#parse">parse(config)</a> ⇒ <code>Promise</code></dt>
<dd><p>Parses RAML service definitions returns a promise containing an object with all parsed values when resolved.</p>
</dd>
</dl>

<a name="DefaultConfig"></a>

## DefaultConfig
Defines a default configuration with all possible configuration options.

**Kind**: global variable  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| input | <code>object</code> | Input configuration. |
| input.paths | <code>array</code> | A list of source paths to look for RAML files. This may contain files and directories. |
| input.recursive | <code>boolean</code> | Whenever to walk recursively through proviced directory paths. |
| input.fileFilter | <code>RegExp</code> | Regular Expression or function for more advanced filtering of files and directories to include. |
| input.templateFile | <code>string</code> | Nunjucks template file used to create templated output. |
| input.contentFilter | <code>string</code> | Provides a pre-render content filter. |
| output | <code>object</code> | Output configuration. |
| output.type | [<code>OutputType</code>](#OutputType) | Output type configuration. |
| output.file | <code>object</code> | Configuration for OutputType.File. |
| output.file.splitting | [<code>FileSplitting</code>](#FileSplitting) | Defines on how file output should be generated. |
| output.file.path | <code>string</code> | Depending on the splitting option a single file or a directory path. |
| output.file.extension | <code>string</code> | Extension to add to each output file if *path* does not aleady represent a file path. |
| output.contentFilter | <code>function</code> | Provides a post-render content filter. |

<a name="OutputType"></a>

## OutputType
Enumeration providing a list of all built-in output types.

**Kind**: global enum  
**Properties**

| Name | Default | Description |
| --- | --- | --- |
| ReturnOnly | <code>ReturnOnly</code> | Just return a string. |
| StdOut | <code>StdOut</code> | Print all to stdout. |
| File | <code>File</code> | Write everything to files. |

<a name="FileSplitting"></a>

## FileSplitting
Enumeration providing a list of all possible file output types.

**Kind**: global enum  
**Properties**

| Name | Default | Description |
| --- | --- | --- |
| AllInOne | <code>AllInOne</code> | Put all results into one big file. |
| OnePerResource | <code>OnePerResource</code> | Create one result file per resource. |

<a name="render"></a>

## render(config) ⇒ <code>Promise</code>
Parses and renders RAML service definitions. Depending on the provided configuration, this method will send its
output to different locations.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | Configuration based on the options provided by [DefaultConfig](#defaultconfig). |

<a name="parse"></a>

## parse(config) ⇒ <code>Promise</code>
Parses RAML service definitions returns a promise containing an object with all parsed values when resolved.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>object</code> | Configuration based on the options provided by [DefaultConfig](#defaultconfig) |

