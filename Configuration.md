# ⚙️ Overview
This article will go over each part of the configuration file and how to effectively customize it. 

# 📄 Example Config File
This is an exmaple configuration file which generates the wiki page for a singlular source file `mypackage/mymodule1/myfile1.py` with the generated file name `MyPackage Utilities API` it also generates the wiki page for every source file in the `mypackage/mymodule2/` directory where each generated file has the name `MyPackage <relative file path> API` where `<relative file path>` is the path to the file in the repo with slashes replaced by dots.

```json
{
  "sources": [
    "mypackage/mymodule1/myfile1.py",
    "mypackage/mymodule2/"
  ],
  "title_prefix": "MyPackage",
  "title_suffix": "API",
  "titles": [
    {
      "source_file": "mypackage/mymodule1/myfile1.py",
      "title": "Utilities"
    }
  ]
}

```

# 🧮 Parameters
This is a list of all the supported configuration file parameters, their types, if they are required, default values and short descriptions about them. 

| Config | Type | Required | Default | Description |
| --- | --- | --- | --- | --- | 
| sources | `Array<string>` | `true` | `[]` | relative locations to the root of the project of source files to process for documentation. This can be both files and directories. | 
| title_prefix | `string` | `false` | `""` | The text to be appended to the front of each title for each source file wiki doc generated | 
| title_suffix | `string` | `false` | `""` | The text to be appended to the back of each title for each source file wiki doc generated | 
| titles | `Array<json>` | `false` | `[]` | A dictionary for defining custom titles to be generated | 
| titles.source_file | `string` | `true` | `""` | the relative location of the source file being given a custom title (must be a file) |
| titles.title | `string` | `true` | `""` | replacement title to use for this source file | 

# ✔️ Valid File Paths
Here is a list of rules for defining file paths in this configuration file. 

- All paths must be relative to the root of the repository. This means that a file named `myfile.py` in the folder `mypackage` would be deonted by `mypackage/myfile.py`
- All paths can NOT start with a leading slash
- Any path to a directory must end in a slash

# 🔠 Languages
Currently `pencil-pusher` only supports python. The config file however, is designed for the potential of more than just python. This means that to enable python file documentation you need to include the `python` config option. for more information on this option and its settings see **[Languages]()**

