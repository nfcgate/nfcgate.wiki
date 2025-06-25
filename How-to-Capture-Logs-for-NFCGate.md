# Capturing Logs with Logcat for NFCGate

There are multiple ways to capture logs from your device:

## Method 1: Using Android Studio

1. Connect your Android device to your computer via USB/WiFi.
2. In Android Studio, go to **View > Tool Windows > Logcat**.
3. Select your device and the NFCGate process from the dropdown menus.
4. If you want to reduce the size of the log, filter by `nfc` *case insensitive*
5. **Kill the Android NFC process** as root: `killall -9 com.android.nfc`
6. Wait for the NFC process to restart, then reproduce your issue in NFCGate
7. Copy the log output from before the _restart_ of the NFC process until right after your issue and attach it to your bug report.

## Method 2: Using adb (Android Debug Bridge)

1. [Install adb](https://developer.android.com/studio/command-line/adb) if you haven't already.
2. Connect your device to your computer via USB/WiFi.
3. Open a terminal or command prompt.
4. Run the following command to start capturing logs: `adb logcat > nfcgate_log.txt`.  
 This will start saving all logs to the file `nfcgate_log.txt`.  
 Note: If you want to reduce the size of the log, filter by `nfc` and `xhook` *case insensitive*
5. In another `adb shell`, **kill the Android NFC process** as root: `killall -9 com.android.nfc`
6. Wait for the NFC process to restart, then reproduce your issue in NFCGate
7. Press Ctrl+C in the logging shell to stop logging.
8. Find `nfcgate_log.txt` in your current directory and attach it to your bug report.

## Tips

* A successful log after NFC Service restart should contain the line `Launching InjectionBroadcastWrapper`
* The log should also contain some `HOOKNFC` and some `NATIVENFC` tags, with some exceptions.
