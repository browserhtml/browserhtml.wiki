@TODO update and merge with https://gist.github.com/paulrouget/326a0f73049ed2dc1e04.

OSX and Linux **only**

```
curl https://hg.mozilla.org/mozilla-central/raw-file/default/python/mozboot/bin/bootstrap.py > bootstrap.py && python bootstrap.py
# Select "1. Firefox for Desktop"
hg clone https://hg.mozilla.org/projects/larch
cd larch
```

Create ```mozconfig``` file:
```
echo 'ac_add_options --enable-application=b2g/graphene' > mozconfig
```

See https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions for details.

Build:
```
./mach build
```

Run:
```
./mach run --start-manifest http://localhost:6060/manifest.webapp
```

You can now follow Setup instructions at https://github.com/mozilla/browser.html .


## Nightly Builds

Gecko Graphene is part of `mozilla/central`. Nighly builds are being worked on ([bug 1218589](https://bugzilla.mozilla.org/show_bug.cgi?id=1218589)).