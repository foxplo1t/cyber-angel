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
