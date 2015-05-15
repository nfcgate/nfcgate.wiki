Sinks are a general model for working with incoming NFC data in an asynchronous, read-only way. They live in `util.sink.*` and implement the `Sink` interface. This page should serve as a general documentation of the design principles behind Sinks.

## Basic Idea
![xkcd 974](http://imgs.xkcd.com/comics/the_general_problem.png)

("[The General Problem](https://xkcd.com/974/)" by [Randall Munroe / xkcd](https://xkcd.com/) is licensed [CC BY-NC 2.5](https://creativecommons.org/licenses/by-nc/2.5/))

A data sink (or short: sink) runs in its own Thread and receives data from the main process using a [BlockingQueue](http://docs.oracle.com/javase/6/docs/api/java/util/concurrent/BlockingQueue.html). The sink will only ever read from that queue, and all NFC data will be provided to it using that queue. It is the responsibility of the Sink to make sure that the queue is never too full to add new elements (which should not be hard for sane Sinks, as there is usually a delay of ~100 ms between data insertions due to network lag).

### Setup
Upon setting up a session, the user gets to choose a number of Sinks he/she wants to use for this specific session. The system will then set up a `SinkManager` Thread with a `BlockingQueue<NfcComm>` and provide the `NfcManager` with a reference to the same BlockingQueue. The MainActivity will then inform the SinkManager about the selected Sinks, which the SinkManager will then initialize (all running in their own Threads), provide each with their own `BlockingQueue` and save references to these Queues. Finally, the main thread of the SinkManager is started.

The `addSink()` function of the SinkManager is overloaded to accept different types of additional parameters, which are then passed to the correct sink in the constructor. If addSink tries to initialize a Sink with incorrect parameters, it will currently silently fail. We should probably introduce an exception for that case.

### Regular operation
Once NFC data is received, it is wrapped in a `NfcComm` object and put into the `BlockingQueue` of the `NfcManager`. Afterwards, regular execution continues on that thread, while the SinkManager retrieves the NfcComm object and relays it to each of the `BlockingQueues` he has stored for the active Sinks. Each of the Sinks can then do whatever it is supposed to do in their own Thread without impacting the execution of the rest of the application.

If a queue is full, the SinkManager will silently skip it and continue with the next. The Sink will not receive that data in that case, and it is the responsibility of the sinks to not let this happen. NfcComm objects contain both raw NFC data and meta information about that data (currently the source of the data). They come in two types, depending on how they are instantiated: Either for Anticollision data (Atqa, Sak, ...) or for regular NFC traffic. Look at the class documentation for further details.

### Shutdown
Once the session is ended, the `NfcManager` sends an interrupt signal to the SinkManager. The SinkManager will then send interrupts to each of the controlled Threads, which will in turn do any cleanup work they have to do (close file handlers, socket, ...) and exit. Finally, the SinkManager will stop.

## Possible applications
There are many things we could do with this model, which is why I chose to develop it instead of simply creating a single thread which dumps data to a file. Some of the things we can do include:
- Dump data to a file (at the moment, they are saved to `/sdcard/nfcgate/logs/$timestamp.txt`), a network stream, a database, a certain file format, an external API, ...
- Refactor the debug display of NFC data to use a Sink
- Improve the debug display to also perform some basic protocol recognition and parsing (e.g. detect DESFire commands and thus make the debug output more readable
- In a more advanced setting, Sinks could also use each other. e.g. the aforementioned parser sink could then instantiate its own debug display or file dump sink to pass its data to. This could lead to some nasty conflicts, but may also provide some nice options for more complicated setups.