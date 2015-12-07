Since Graphene is being built directly into Servo, building it is easy.

## Build

[Build Servo](https://github.com/servo/servo#prerequisites)

Then spin up a demo server

## Run

To run Servo in Graphene mode:

```bash
./mach run <debug or release> -- -b --pref dom.mozbrowser.enabled <url>
```

Example:

```bash
./mach run -d -- -b --pref dom.mozbrowser.enabled http://localhost:6060
```
