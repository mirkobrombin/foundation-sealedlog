# sealedlog

Writes the events of a system component into the sealed log of an Atom Loops machine: the
record of what happened from the firmware to the session that survives a crash.

- `Open` gives the `Writer` of a component, by the name the dictionary of the system knows it
  under. `Writer.Log` and `Writer.LogValue` send an event, such as `start`, `ready` or
  `battery-critical`, to the collector. On a machine without a sealed log they do nothing.
- `Find`, `CodeOf` and `Encode` are the steps underneath: the component in a dictionary, the
  code of one of its events, and the bytes of a record.

## Use

```
dependency sealedlog ^0.1.0 registry foundation
```

```foundation
import sealedlog

fn main(arguments [String]) i32 {
    const log = sealedlog.Open("powerd")
    // A machine without a sealed log has nowhere to put the event.
    discard log.Log("start")
    0
}
```

## License

MIT OR Apache-2.0.
