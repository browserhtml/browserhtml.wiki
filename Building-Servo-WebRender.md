These instructions are temporary, while Servo works to land WebRender in master.

in `~/foobar/`

```
git clone https://github.com/servo/core-foundation-rs.git
git clone https://github.com/servo/core-graphics-rs.git
git clone https://github.com/servo/core-text-rs.git
git clone https://github.com/glennw/webrender.git
git clone https://github.com/glennw/webrender_traits.git
git clone https://github.com/glennw/servo.git servo-webrender
```

create ~/foobar/.cargo/config

with this content:

```
paths = ['core-text-rs', 'core-graphics-rs',  'core-foundation-rs', 'webrender', 'webrender_traits']
```

in `servo-webrender`:

```
git checkout -b webrender origin/webrender
./mach build -r
```


At the moment, there's a crash at startup. To fix it, in servo-webrender:
`cp -r ../webrender/res/* ./resources/`

To run it:

```
./mach run -r -- -w -b --pref dom.mozbrowser.enabled http://localhost:6060
```

(notice the "-w")