# Table of Contents

* [pencil\_pusher.github\_api](#pencil_pusher.github_api)
  * [GithubAPI](#pencil_pusher.github_api.GithubAPI)
    * [\_\_init\_\_](#pencil_pusher.github_api.GithubAPI.__init__)
    * [clone\_repo](#pencil_pusher.github_api.GithubAPI.clone_repo)
    * [full\_update](#pencil_pusher.github_api.GithubAPI.full_update)
    * [get\_public\_file](#pencil_pusher.github_api.GithubAPI.get_public_file)

<a name="pencil_pusher.github_api"></a>
# pencil\_pusher.github\_api

Wrapper class for managing complex github commands needed to be
executed for this action

<a name="pencil_pusher.github_api.GithubAPI"></a>
## GithubAPI

```python
class GithubAPI()
```

<a name="pencil_pusher.github_api.GithubAPI.__init__"></a>
#### \_\_init\_\_

```python
 | __init__(personal_access_token: str = "")
```

Creates a new GithubAPI wrapper object for computing
complex github operations

**Arguments**:

- `personal_access_token` _str_ - the github token to use
  for authentication.

<a name="pencil_pusher.github_api.GithubAPI.clone_repo"></a>
#### clone\_repo

```python
 | clone_repo(owner: str, repo: str, local_path: str = "")
```

Clones a given github repo to a given local file path

**Arguments**:

- `owner` _str_ - the owner of the repo
- `repo` _str_ - the name of the repo
- `local_path` _str_ - the local path to store this repo

<a name="pencil_pusher.github_api.GithubAPI.full_update"></a>
#### full\_update

```python
 | full_update(owner: str, repo: str, path: str)
```

stages, commits and pushes all changes to a git repo
in the given directory.

NOTE: will not create a commit if no files were changed

**Arguments**:

- `owner` _str_ - the owner of the repo
- `repo` _str_ - the name of the repo
- `path` _str_ - the location of the repo

<a name="pencil_pusher.github_api.GithubAPI.get_public_file"></a>
#### get\_public\_file

```python
 | @staticmethod
 | get_public_file(owner: str, repo: str, file_path: str, personal_access_token: str = "") -> str
```

Gets a file from a public repo

**Arguments**:

- `owner` _str_ - the owner the repo being queried
- `repo` _str_ - the name of the repo being queried
- `file_path` _str_ - the relative path of the file
  in the repo being queried
- `personal_access_token` _str_ - the github token used
  for authentication, required for private repos

