## Browser options

Browser.html can be passed following query (or) cli arguments to enable / disable certain features. When you run browser.html with servo you should them as query arguments, if you run with Electron you can pass them to as CLI arguments.

#### log

Enable logging that will print every step in the update loop. It adds a lot of nice to the output and has impact on performance. As servo does not really produces useful output for logged objects you could set `log=json` to serialize all objects to JSON before printing them out.

**Servo:**
```
servo -w -perf dom.mozbrowser.enabled http://localhost:6060\?log=json
```

on electron (Note: we only pass a flag below rather than `--log json` as electron can print objects, although you still could do it).

**Electron**:
```
electron . --log
```

#### record

If `record` flag is passed, session recording / snapshotting tool will be enabled (disabled by default). When `recording` is enabled you can take state snapshots and print them to the output or publish them with gists that can later be replayed on demand.


When enabled following keyboard shortcuts do following things:

- `cmd-alt-3`: Take state snapshot
- `cmd-alt-4`: Strat recording a session
- `cmd-alt-5`: Fining recording a session


**Servo:**

```
servo -w -perf dom.mozbrowser.enabled http://localhost:6060\?record
```

**Electron:**

```
electron . --record
```

#### replay

If `record=recordurl.json` is passed, session replay tool will fetch the recorded session from the passed url and load browser in exactly same state as was described in session. Tool helps sharing reproducible errors with others.

**Servo:**

```
servo -w -perf dom.mozbrowser.enabled 'http://localhost:6060?replay=https://api.github.com/gists/a7fcd13b7eb7c0450d4532b9f3e579a1'
```

**Electron:**

```
electron . --replay https://api.github.com/gists/a7fcd13b7eb7c0450d4532b9f3e579a1
```

#### raf=timer

If `raf` is set to `timer`, custom `setTimeout` based `requestAnimationFrame` implementation will be used. This makes it possible to avoid overhead of `requestAnimationFrame` implementation currently present in servo. For details see: [servo/servo#10050](https://github.com/servo/servo/issues/10050)

**Servo:**
```
servo -w -perf dom.mozbrowser.enabled http://localhost:6060\?raf=timer
```

**Electron**:
```
electron . --raf timer
```


#### progressbar=standalone

If browser is passed `progressbar` argument with `standalone` as value then standalone progressbar implementation will be enabled that will be animated independently of the application update & render loops. This will avoid all of the overhead associated with an abstraction used by browser.html (this is temporary measure until more substantial work is done in minimizing overhead).

**Servo:**
```
servo -w -perf dom.mozbrowser.enabled http://localhost:6060\?progressbar=standalone
```

**Electron**:
```
electron . --progressbar standalone
```
