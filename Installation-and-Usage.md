## Installation and Base Setup
- Installing **pyenv-multiuser** is simple.

    git clone https://github.com/macdub/pyenv-multiuser $(pyenv root)/plugins/pyenv-multiuser

- After the plugin is installed, it is time to setup the plugin. **NOTE:** This only needs to be done once.

    pyenv multiuser setup

This command will modify the pyenv install to use the user specific shims directory.

Each user will need to perform one of the following setups:
1. Use the *init* command to setup their local shims directory

```bash
pyenv multiuser init

# Add these lines to the appropriate profile before the pyenv init calls
export PYENV_LOCAL_SHIM="$HOME/.pyenv_local_shim"
export PATH="$PYENV_LOCAL_SHIM:$PATH"
```

2. Manually setup the local shim directory

```bash
# The local shim directory can be named anything and placed anywhere
# below is just an example
mkdir $HOME/.my_pyenv_shims

# Add this line to the appropriate profile before the pyenv init calls
export PYENV_LOCAL_SHIM="$HOME/.my_pyenv_shims"
export PATH="$PYENV_LOCAL_SHIM:$PATH"
```

In either case, the key is the environment variable *PYENV_LOCAL_SHIM*. The user profile should have something that looks similar to this:

```bash
# example profile setup
export PYENV_LOCAL_SHIM="$HOME/.pyenv_local_shim"
export PATH="$PYENV_LOCAL_SHIM:$PYENV_ROOT/bin:$PATH"
eval "$(pyenv virtualenv-init -)"
```

## Commands
### *setup*
```
pyenv multiuser setup
```
This command is used to setup the base multiuser plugin and should only be run once. It makes changes to have pyenv look under the PYENV_LOCAL_SHIM environment variable for shims.

### *init*
```
pyenv multiuser init
```
This command is used to setup the individual user's local shim directory. It is optional to use this command as one can follow the manual steps from above.

### *update*
```
pyenv multiuser update
```
This command is used to update the pyenv environment and expects that the **pyenv-update** plugin is installed. This command should be used over the standard `pyenv update` command when using the **pyenv-multiuser** plugin. Since this plugin makes code changes to the pyenv install, `pyenv update` will fail due to it finding a dirty repo. This command will restore the base code to avoid the dirty repo issue. Once the update is complete, it will reapply the changes needed to have the plugin work as normal.

### *uninstall*
```
pyenv multiuser uninstall
```
This command is used to uninstall the pyenv-multiuser plugin. Similar to the update command, it will restore the files that it changed to the pyenv base code. Then it will remove the pyenv-multiuser plugin restoring the standard pyenv functionality. At this point the `$PYENV_LOCAL_SHIM` directory and environment variable can be removed; the profile can be updated to omit the `$PYENV_LOCAL_SHIM` from the path as well.