# 💻 Python
Python is the original language this project was designed for. The package used to generate the documentation provides support for most forms of docstrings. Below are the python specific configs. 

# ⚙️ Configs
| config name | type | default | required | description | 
| ---         | ---  | ---     | ---      | ---         |
| include_init_files | `bool` | `False` | `False` | A flag denoting if `__init__` files should be included when generating documentation. |
| include_main_file | `bool` | `False` | `False` | A flag denoting if the `__main__` file should be included when generating documentation. |
| module | `str` | `'<repo-name>'` | `False` | The name of the module being documented, default value is the name of the repo |