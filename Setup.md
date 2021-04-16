# 📄 Overview
This article will go over how to setup `pencil-pusher` in your repository. Specifically this will cover creating the action file and a basic configuration file. For more information on customizing your configuration see **[Configuration](https://github.com/stephend017/pencil-pusher/wiki/Configuration)** where each part of the configuration file is explained.

# 🏃 The Action File
The template action file is very simple and only requires 1 parameter be passed which the github action built-in `secrets.GITHUB_TOKEN` which is required to give `pencil-pusher` permission to read from the repository and write to the repository's wiki automatically. All you need to do is copy this file into your `.github/workflows/` directory in the repository you want to run this in.

```yaml

name: Publish Docs

on:
  push:
    branches: [ main ] 

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
        # the only change you might make to this file is here.
        # this would use the main branch which is also the development
        # branch of this project. It is recommended that you change 
        # to the tag of the most recent release i.e. 
        # stephend017/ghapd@v1.0.0 which will prevent new changes 
        # from breaking the workflow you configure
        - uses: stephend017/pencil-pusher@main
          with:
            github_token: ${{ secrets.GITHUB_TOKEN }}
```

# ⚙️ Configuration File
This is the most basic version of the configuration file required for this action to run. It should be stored in the root of the repository and named `pencil_pusher.config.json`. For more information on how to further customize this file see the **[Configuration](https://github.com/stephend017/pencil-pusher/wiki/Configuration)** page

```json
{
  "sources": [
    "mypackage/"
  ]
}
```

> this will generate source documentation for every file in the package `mypackage` which is located at the root level of the repository.


Once both of these steps are completed your action should be all set to run. 
