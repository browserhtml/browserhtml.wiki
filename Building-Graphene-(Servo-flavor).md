Since Graphene is being built directly into Servo, building it is easy.

First, [Build Servo](https://github.com/servo/servo#prerequisites). Nothing special here.

To run Servo in Graphene mode:

```bash
./mach run <debug or release> -- -b --pref dom.mozbrowser.enabled <url>
```

Example:

```bash
./mach run -d -- -b --pref dom.mozbrowser.enabled http://localhost:6060
```

## Running pre-built binaries

If you want to run Browser.html in a pre-built Servo binary, the command is similar, but instead of using `mach`, you pass all the arguments after the `--`.

```bash
./servo -b --pref dom.mozbrowser.enabled http://localhost:6060
```