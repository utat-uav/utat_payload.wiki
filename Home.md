To build the executables, create a build directory (ie.`\utat_payload\build`).
Run `cmake` followed by `make` in the build directory.

The `.\init_teledyne` script needs to be run first. It calls aravis tools.
Next, move `.\utxPayload` to the user directory (the one with `\Documents` and `\Pictures`) and run `.\utxPayload`.

To shutdown the odroid, run `shutdown now -h`.