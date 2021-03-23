# Table of Contents

* [pencil\_pusher.process\_util](#pencil_pusher.process_util)
  * [ProcessUtil](#pencil_pusher.process_util.ProcessUtil)
    * [execute](#pencil_pusher.process_util.ProcessUtil.execute)

<a name="pencil_pusher.process_util"></a>
# pencil\_pusher.process\_util

<a name="pencil_pusher.process_util.ProcessUtil"></a>
## ProcessUtil

```python
class ProcessUtil()
```

<a name="pencil_pusher.process_util.ProcessUtil.execute"></a>
#### execute

```python
 | @staticmethod
 | execute(command: List[str], cwd: str = "./", stdout: int = subprocess.PIPE) -> int
```

runs a given command to completion using subprocess then
returns the return code

**Arguments**:

- `command` _List[str]_ - the command to run, where each element in the list
  is either a command or its arguments
- `cwd` _str_ - the directory to run this command in
- `stdout` _int_ - the file to write the output to

