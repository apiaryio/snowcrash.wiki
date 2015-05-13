
## Source map format in Snow Crash

The source map format used in Snow Crash output is a set of semicolon-separated number pairs. Every pair represent a continuous range in the `:<character index>:<character count>` format.

Note a warning can span across several non-continuous blocks. 

#### Examples

```
:48:4
```

```
:16:9;29:2
```

## Using Drafter CLI 

If you are using the [Drafter CLI tool](https://github.com/apiaryio/drafter#command-line-tool) you can pass it the `-u` (`--use-line-num`) argument to print line numbers and columns instead.

