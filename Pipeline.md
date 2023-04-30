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
> # The "enviroment-format" is the default format used in documentation.
> # Just replace `weblnp` with the right command specified for your operating system.
> $ weblnp help
> ```

## Commands
Even considering there's already the Help Command, here's a list with all commands supported by the WebLNP Pipeline.
Not all commands might work on all scripts the same or even at all, so this list tries to specify differences and details about them.

### Help
- Displays a list with commands supported by the pipeline-script used.
- Works everywhere.
- Only requires `/meta/header.txt` to work.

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