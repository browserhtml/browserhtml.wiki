OSX and Linux **only**

```
curl https://hg.mozilla.org/mozilla-central/raw-file/default/python/mozboot/bin/bootstrap.py > bootstrap.py && python bootstrap.py
# Select "1. Firefox for Desktop"
hg clone https://hg.mozilla.org/projects/larch
cd larch
```

Create ```.mozconfig``` file with
```
mk_add_options MOZ_OBJDIR=@TOPSRCDIR@/obj-@CONFIG_GUESS@
mk_add_options MOZ_MAKE_FLAGS="-j4" # (replace 4 with your number of CPUs)
ac_add_options --enable-application=b2g/graphene
```

See https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions for details.

Run
```
make # Go grab a coffee, this might take some time
cp -r obj-x86_64-apple-darwin14.1.0/dist/B2G.app /Applications/
```

You can now follow Setup instructions at https://github.com/mozilla/browser.html .
