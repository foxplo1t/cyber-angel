# How it works, step by step

[Back to the overview](../README.md)

## The parts

```mermaid
flowchart TB
    subgraph browser["Browser"]
        ui["Pages, editor and console"]
        art["ASCII art, drawn with WebGL"]
        bc["Encryption"]
        ui --- bc
    end
    subgraph server["Website"]
        sc["Encryption"]
        login["Sign-in and devices"]
        jobs["Commands and output"]
        db[("SQLite")]
        sc --- login
        sc --- jobs
        login --- db
        jobs --- db
    end
    subgraph pico["Pico 2 W"]
        link["Line to the website"]
        pc["Encryption"]
        run["Script runner"]
        duck["DuckyScript"]
        net["Wi-Fi"]
        usb["USB keyboard and mouse"]
        link --- pc
        link --- run
        link --- net
        run --- duck
        run --- usb
        duck --- usb
    end
    bc <--> sc
    pc <--> sc
```

The encryption exists three times, in JavaScript, PHP and Python, because each part runs somewhere else. All three have to produce exactly the same bytes. The tests compare the PHP and Python versions with each other, and the Python one with published reference results.

## Adding a board

```mermaid
sequenceDiagram
    actor You
    participant Website
    participant Installer as Installer on your computer
    participant Pico
    You->>Website: Get a pairing code
    Website-->>You: A code that works once, for 15 minutes
    You->>Installer: Run it with the Pico plugged in
    Installer->>Pico: Copy CircuitPython and the software
    You->>Installer: Type the Wi-Fi details and the code
    Note over Website,Installer: Encrypted with a key made from the code.<br/>The code itself is never sent.
    Installer->>Website: I have the code
    Website-->>Installer: A new key for this Pico only
    Installer->>Pico: Save the key
    Pico->>Website: First check-in
```

![The page that shows a pairing code](../images/pairing.png)

Most ESP32 boards never show up as a drive, so the installer talks to its console over the USB cable instead. It copies the board's files to a temporary folder, does the same steps there as for a Pico, sends back only what changed, and compares checksums at the end.

## Sending a command

The website can't call a board, so it leaves the command where the board will find it at its next check-in.

```mermaid
stateDiagram-v2
    [*] --> Refused: the Pico is offline
    [*] --> Waiting: the Pico is online
    Waiting --> Taken: the Pico checks in
    Waiting --> Dropped: nobody came for 10 seconds
    Taken --> Done: the Pico answers
    Taken --> GivenUp: no answer for 60 seconds
    Refused --> [*]
    Dropped --> [*]
    Done --> [*]
    GivenUp --> [*]
    GivenUp: Given up
```

A command that nobody picks up is thrown away, and you are told so. This matters for a device that can type on a computer: a forgotten Run must not go off the next time the board is plugged in.

Boards check in every 0.6 seconds while someone is watching and every 4 seconds otherwise. After 15 seconds of silence a board is shown as offline.

## Keeping a running script under control

The board runs one program at a time. Without help, `while True:` would keep it from ever talking to the website again. So before a script starts, each loop gets a small call that takes care of the connection:

```python
# What you write
while True:
    print("Hello")

# What the board runs
while _ca_t() and (True):
    print("Hello")
```

```mermaid
flowchart LR
    s["Script on the board"] --> w["Add a check-in<br/>to every loop"]
    w --> r["Run"]
    r --> l{"Next turn<br/>of a loop"}
    l --> p["Send output,<br/>look for commands"]
    p --> q{"Stop<br/>pressed?"}
    q -- "no" --> r
    q -- "yes" --> x["End the script"]
```

No line is added or moved, so an error message points to the same line you see in the editor:

![An error on line 6, shown in the console](../images/error.png)

Arduino sketches, C, JavaScript, TypeScript, Lua, BASIC and Forth go through one more step first. The board reads the script, writes the same program in Python, and keeps that next to the script so the next start is quick. It also keeps a list of which Python line came from which line of the script, so errors still point to the right place.

## Starting up and recovering

A board may be somewhere hard to reach, so it has to recover by itself.

```mermaid
flowchart TB
    on["Power on"] --> flag{"USB drive mode<br/>asked for?"}
    flag -- "yes" --> drive["Show the files as a USB drive"]
    flag -- "no" --> hide["Hide the drive and act as<br/>a keyboard and mouse"]
    drive --> wifi["Join a known Wi-Fi"]
    hide --> wifi
    wifi --> auto{"Start-up script set?"}
    auto -- "no" --> check
    auto -- "yes" --> bad{"Did it crash the<br/>board last time?"}
    bad -- "yes" --> skip["Skip it and say so"]
    bad -- "no" --> run["Run it"]
    skip --> check["Check in with the website"]
    run --> check
    check --> lost{"Never online for<br/>3 minutes?"}
    lost -- "yes" --> next["Show the USB drive at the next start,<br/>so the settings can be repaired"]
    lost -- "no" --> check
```

If the website can't be reached, the board waits a little longer after each failed attempt, up to a minute.

## Updating a board over Wi-Fi

The website holds the boards' software next to the panel. When a board has an older version, the Picos page offers an update. The panel asks the board for checksums of what it has, and sends only the files that differ.

```mermaid
flowchart TD
    a["Panel sends the new files"] --> b{"All checksums right?"}
    b -- "no" --> stay["Nothing changes"]
    b -- "yes" --> c["Set aside next to the old files,<br/>then restart"]
    c --> d["At the start, swap old and new"]
    d --> e{"Online within 3 minutes?"}
    e -- "yes" --> f["Delete the old files"]
    e -- "no, or it cannot start" --> g["Restart and swap back"]
```

Only files that differ are written. The swap is a list of small steps, and each one can tell whether it was already done, so a power cut in the middle is harmless: the next start continues where the last one ended. A test cuts the power at every single step to check this. The one exception is the first update from version 2.0.0, which has a few milliseconds while the start-up file itself is replaced.

## Running scripts by the clock

A Pico has no clock that survives a power cut. It gets the time from the website instead: every answer carries it, signed like everything else.

```mermaid
flowchart TD
    sync["Website answers:<br/>the time, and the hours<br/>your zone is ahead"] --> due{"Is a timer due?"}
    due -- "no" --> sync
    due -- "yes" --> busy{"Is a script<br/>running?"}
    busy -- "no" --> run["Run it"]
    busy -- "yes" --> wait{"Free within<br/>10 minutes?"}
    wait -- "yes" --> run
    wait -- "no" --> skip["Skip it, and say so<br/>in the console"]
```

The timers are stored on the Pico, so they work with every browser closed, and go on if the Wi-Fi drops. The website works out the time zone, because it knows the rules for summer time and a small board does not. When the clocks go back and an hour happens twice, a daily timer still runs once.

## Keystroke scripts

A DuckyScript file has one command per line. The board reads it and presses the keys over USB:

```
DEFAULTDELAY 50
PRINT Opening Notepad
GUI r
DELAY 600
STRINGLN notepad
DELAY 1200
STRINGLN Hello from Cyber Angel.
```

A keyboard sends key positions, not letters, so the board has to know which layout the computer uses. US and UK are built in.

![The DuckyScript file open in the editor](../images/keystrokes.png)
