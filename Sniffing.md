* It is normally not possible to Sniff NFC, see the Anti-Collision-Protocol: [libnfc wiki](http://nfc-tools.org/index.php?title=Libnfc:nfc-anticol#Background)

* This could be a possibility nevertheless: http://www.libnfc.org/community/topic/200/passive-target-mode-initialization-without-secondary-reader/

It was possible to build a sniffer with the nfc-emualte-uid tool and two readers

Problems
* the sniffed bytes are **not** always equal
* the bytes could not read fast enough from the buffer: We get 2 conversations in the same buffer, which we can not distinguish