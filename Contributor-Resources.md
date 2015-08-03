Resources for aspiring contributors to this project.

## Developers
If you want to contribute code, here is a list of relevant wiki-pages:
- If you are interested in doing something *passive* with the NFC data passing through the system, look at [Sinks](https://github.com/nfcgate/nfcgate/wiki/Sinks)
- If you are interested in doing something *active* with the NFC data, look at [Filters](https://github.com/nfcgate/nfcgate/wiki/Filters)
- If you want to extend the networking protocol and introduce new messages, you will have to change the Protobuf files. These files are in a [separate repository](https://github.com/nfcgate/protocol), as they are shared between several applications. The same repository contains the documentation of the protocol itself.

General hints:
- Running the android emulator on Linux requires the following extra steps in Android Studio: Run->Edit Configurations->Emulator->Additional command line options: `-verbose -no-audio`. But the emulator is of limited use anyway, as it does not support NFC.

## Designers
...

## Translators
...