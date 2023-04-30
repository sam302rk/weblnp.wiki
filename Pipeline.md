# Introduction
The Pipeline is a collection of helpful commands for contributers bundled inside a single script for Linux, MacOS and Windows.<br>
There are no hard dependencies but python is required for the `sort` and `serve` commands.

# Usage

Methods to access the Pipeline:
- Using the bash script (MacOS/Linux) (`./weblnp`)
- Using the batch script (Windows/DOS) (`.\weblnp.bat`)
- Using the bash script with [enviroment mode](#enabling-enviroment-mode) enabled (MacOS/Linux) (`weblnp`)

To view a list with available commands, just run the `help` command using your preferred method.
> **Example**<br/>
> Running help using the enviroment mode inside bash:<br>
> ```
> $ weblnp help
> ```

# Enviroment mode

> **Warning**<br/>
> The enviroment mode is currently only supported on Linux or MacOS.

## Enabling Enviroment mode
To enable the Enviroment mode, you need to run following command:
```bash
$ ./weblnp_env
```
After that, you can call the `weblnp` command.

## Disabling Enviroment mode
To exit the Enviroment mode, you just need to run `weblnp exit`.

Alternatively you can also run `unset -f weblnp`, which unbinds the weblnp function, which was defined by the `weblnp_env` script.