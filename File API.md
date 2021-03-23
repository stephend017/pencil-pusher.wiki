# Table of Contents

* [pencil\_pusher.file\_util](#pencil_pusher.file_util)
  * [FileUtil](#pencil_pusher.file_util.FileUtil)
    * [query\_directory](#pencil_pusher.file_util.FileUtil.query_directory)

<a name="pencil_pusher.file_util"></a>
# pencil\_pusher.file\_util

<a name="pencil_pusher.file_util.FileUtil"></a>
## FileUtil

```python
class FileUtil()
```

<a name="pencil_pusher.file_util.FileUtil.query_directory"></a>
#### query\_directory

```python
 | @staticmethod
 | query_directory(directory: str, include_extensions: List[str]) -> List[str]
```

Returns a list of file paths in the given directory and any
of its containing sub directories

**Arguments**:

- `directory` _str_ - the directory to query
- `include_extensions` _List[str]_ - a list of file extensions
  that should be included in the result set. any files
  with extensions not defined here will be ignored.
- `Note` - this should only inlcude the extension name
  and not a prefixed '.'

