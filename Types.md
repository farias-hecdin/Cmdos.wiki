# Types

```nim
type
  CmdosOpt* = object
    names*: seq[string]
    inputs*: seq[string]
    desc*: string
    label*: string

  CmdosCmd* = object
    names*: seq[string]
    desc*: string
    opts*: seq[CmdosOpt]

  Cmdos* = object
    name*: string
    version*: string
    cmds*: seq[CmdosCmd]
```

```nim
type
  CmdosData* = seq[tuple[data: seq[string]]]
```
