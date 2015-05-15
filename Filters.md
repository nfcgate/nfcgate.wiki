Filters are the active counterpart to the passive [Sink](https://github.com/malexmave/nfcgate/wiki/Sinks) system. This page serves as a documentation of the general principles behind Filters.

## Basic Idea
Filters receive NFC data, do something with it, and then return a (potentially modified) piece of NFC data. They run on the same thread as the NFC code, as that code needs to wait on their results anyway before proceeding. Accordingly, filters should be as fast as possible, because they add to the delay the reader perceives and thus increase the chances of hitting some sort of timeout.

### Filter architecture
Individual filters are assembled from one `Conditional` and one `Action` object. Conditionals include "Is equal to...", "Begins with...", "Ends with...", and so on. Actions include "Replace APDU" (replaces the whole message), "Replace bytes" (replaces individual bytes), "Append", "Prepend", "Fuzz" (flip individual bits with a certain probability).

They are combined into a Filter object by passing them to the Filter class constructor. During operation, the Filter class will call the conditional to check if the action should be run. This design allows us to more easily implement new combinations of conditionals and actions without redundant code.

### Setup
    Card Reader
    Phone 1
    (1)
    Network
    Phone 2
    (2)
    Card
    Phone 2
    (3)
    Network
    Phone 1
    (4)
    Card Reader

Like [Sinks](https://github.com/malexmave/nfcgate/wiki/Sinks), Filters are managed by a management class, in this case, the `FilterManager`. New (initialized) Filter objects are added to the FilterManager using the `addCardDataFilter(Filter)` and `addHCEDataFilter(Filter)` methods.
- `addHCEDataFilter(Filter)` adds the filter in positions (1) and (2) in the figure above
- `addCardDataFilter(Filter)` adds the filter in positions (3) and (4)
- Anticollision data gets its own function: `addAnticolDataFilter(Filter)`

This setup means that each APDU is filtered by both parties. In the first iteration, two clients will not communicate what filters they have set up, it is the responsibility of the users to coordinate their filters. Later iterations may or may not change that.

### Regular operation
During regular operation, the FilterManagers `filterHCEData(NfcComm)`, `filterCardData(NfcComm)` and `filterAnticolData(NfcComm)` functions are invoked by the `NfcManager`. The FilterManager will then invoke the `filter(NfcComm)` function of each Filter registered to that type of data. The filters are invoked in a "first-come-first-served" fashion, and consecutive filters use the return value of the previous filter. Once all filters have been processed, the FilterManager returns the final `NfcComm` to the `NfcManager`, which can then proceed with its normal operation.

### Shutdown
As Filters are not supposed to have any interactions with external services, they do not have to be explicitly shut down. It is enough to null the references and let the garbage collector do the work.

## Possible applications
Possible applications include:
- Dynamically replacing UIDs or other NFC data to see how the reader copes with it
- Sending malformed NFC data (fuzzing)
- ...

### Example
Let's look at an example on how Filters can be used. First, the FilterManager is initialized (this happens automatically, but looks like this):
```java
mFilterManager = new FilterManager();  // Initialize FilterManager
mNfcManager.setFilterManager(mFilterManager);  // mNfcManager contains an initialized NfcManager
```

Next, we have to decide what we want to filter for. Let's choose something easy: If a card sends a SELECT (0x5A) to a specific AID (say, 0x11 0x22 0x33), we want to change the AID to 0x44 0x55 0x66. This would look like this:
```java
byte[] targetAid      = new byte[] {(byte) 0x5A, 0x11, 0x22, 0x33};  // Define the target byte[]
byte[] replaceAid     = new byte[] {(byte) 0x5A, 0x44, 0x55, 0x66};  // Define the new content
Conditional detectAid = new Equals(targetAid, Conditional.TARGET.NFC);  // Tell the Conditional to look for targetAid in NFC data
Action replaceAction  = new ReplaceContent(replaceAid, Action.TARGET.NFC);  // Define the replacement action
Filter replaceFilter  = new Filter(detectAid, replaceAction);  // Initialize the Filter object
mFilterManager.addHCEDataFilter(replaceFilter);  // Pass the Filter object to the FilterManager
```

Now, every bit of NFC data coming from the Reader that is passing through the System will be passing through that filter, and any SELECT matching the `targetAid` defined above will be replaced with the `replaceAid`.

Note that there are many different ways the same thing could have been achieved: We could have used a `ReplaceBytes` filter with an offset of 1 to replace only the three AID bytes, we could have used a different conditional, and so on.

## Future versions
There are some features that will not be part of the first iteration of Filters, but would be cool to have in later versions. They include:
- A proper GUI, so filters don't have to be hardcoded
- Generating filters from Session recordings
- Persistent saving of filters using SQLite / Protobuf / Whatever
- Notifying the other party which filters are active
- More control over Filter order
- Stateful filters that observe all traffic and modify it based on stateful rules (will be hard to implement properly, but very powerful)

## Open Problems
- What type of filters will be allowed? (Tendency: Begins with... ends with... contains... all...)
- What operations will be allowed? (Tendency: replace (certain bytes or the whole message), append, prepend, fuzz (flip bits with certain probability))
- Filter persistence: How are filters saved across sessions (for reuse)? (Tendency: internal sqlite database, potentially + protobuf)