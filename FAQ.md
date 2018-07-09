# Frequently asked questions

## Cubeviz won't start up (Unicode errors)

Some users have seen (traceback) errors that end in something like:

```
UnicodeDecodeError: 'ascii' codec can't decode byte 0xce in position 190: ordinal not in range(128)
```

Users who used XQuartz/X11 Terminal as opposed to the native Mac Terminal have seen that error and CubeViz then fails to load up. There are two solutions:

1. Use the native Mac Terminal program (or ITerm2)

2. Use the XQuartz/X11 Terminal but startup CubeViz with `env LC_CTYPE=en_US.utf-8 cubeviz`