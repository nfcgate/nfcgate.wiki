## Complete stack of the protocol

![NFC Protocol Stack](http://upload.wikimedia.org/wikipedia/commons/3/33/NFC_Protocol_Stack.png)
* Wikipedia: http://en.wikipedia.org/wiki/Near_field_communication
* Open-NFC: http://open-nfc.org/documents/PRE_NFC_0804-250%20NFC%20Standards.pdf

## Desfire Codes
### Are there 3 types of Desfire protocols?! ([Source](http://stackoverflow.com/questions/20055497/emulate-mifare-card-with-android-4-4))
* native protocol: As this protocol does not use APDUs according to ISO/IEC 7816-4 its not possible to emulate it using Android HCE.
* wrapped native protocol: This protocol uses APDUs according to ISO/IEC 7816-4, however, readers will typically not issue a SELECT command using the DESFire AID when starting to communicate with a card in wrapped native command mode.
* ISO protocol: This protocol is based on ISO/IEC 7816-4 and uses application selection by AID. Thus, it may be possible to emulate this protocol using Android HCE.

## Desfire Codes ISO/IEC 7816-4
* MF = Master File
* EF = Elementary File
* [Example?](http://www.wrankl.de/JavaPC/ChangeFiles.html)
* Source: Libnfc, utils/nfc-emulate-forum-tag4.c:148: `#define ISO7816_SELECT         0xA4`, `#define ISO7816_READ_BINARY    0xB0`, `#define ISO7816_UPDATE_BINARY  0xD6`

### Known Issue with the Nexus S
Historical byte (see [Wikipedia](http://de.wikipedia.org/wiki/Answer_to_Reset#Die_Historical_Characters)) can *not* be read when using a Nexus S.