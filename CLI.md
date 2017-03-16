### Command-line interface

```
raml2md --help

Usage: raml2md [options] [path]

Options:

  -h, --help                 output usage information
  -r, --recursive            Scan <path> recursively.
  -t, --template <template>  Template file to use for output generation.
  -o, --output-type <type>   Where to put the output. Possible values: stdout, file, file-per-resource.
  -f, --output-file <file>   File to output results to if output type is file.
  -p, --output-path <path>   Path to output results to if output type is file-per-resource.
  -c, --config <file>        Path to a JSON config file to use.
  --output-ext <extension>   File extension of result files if output type is file-per-resource.
  --file-filter <regexp>     RegExp for filtering files.
```

#### Config file

The config file represents all configuration options available to run the tool from command line. These are almost the same options as shown in the [DefaultConfig](../defaultconfig) section of the API description. In order to use the module programmatically, you will have to use the [DefaultConfig](../defaultconfig) settings instead.

```JS
{
    "input": {
        "paths": [],
        "recursive": false,
        "fileFilter": "\\.raml$",
        "templateFile": "./templates/index.njk"
    },
    "output": {
        "type": "StdOut",
        "file": {
            "splitting": "AllInOne",
            "path": null,
            "extension": ".md"
        }
    }
}
```
