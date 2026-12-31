# Cyber Angel

**A website that remote-controls a group of Raspberry Pi Pico 2 W and ESP32 boards.** Pick a board, upload a script from a phone or computer, press Run, and watch its output live. Scripts can be Python, Arduino sketches, C, JavaScript, TypeScript, Lua, BASIC, Forth or DuckyScript, or put together from blocks. They can also run by the clock, boards can talk to each other without the internet, and a Pico, ESP32-S2 or ESP32-S3 can act as a USB keyboard and mouse.

![The Scripts page: a file list and editor on the right, the board's live console on the left](images/run-python.png)

This page explains what the project does, why I built it and how it works. The source code is in a private repository.

| | |
| --- | --- |
| **On the board** | Python (CircuitPython 11) on a Raspberry Pi Pico 2 W or an ESP32 (classic, S2, S3, C3, C5 or C6), small microcontrollers with Wi-Fi. I use it on a Pico; the ESP32 boards are tested in simulation so far |
| **On the server** | PHP 8 and SQLite, with no framework |
| **In the browser** | Plain JavaScript, CSS and WebGL, built into a single page |
| **Security** | AES-256, HMAC-SHA256, X25519, one key per device |
| **Tests** | 337 automated tests that run the real website code against simulated boards and use the page in a real browser |

**Contents:** [Why I built it](#why-i-built-it) · [How it works](#how-it-works) · [A tour](#a-tour) · [Boards that talk to each other](#boards-that-talk-to-each-other) · [BadUSB](#badusb-the-board-as-a-keyboard) · [Security](#security) · [Problems I had to solve](#problems-i-had-to-solve) · [Testing](#testing) · [Limits](#limits)

More detail: [how it works, step by step](docs/how-it-works.md) and [the security design](docs/security-design.md).

## Why I built it

**To control my boards from anywhere.** Changing a script on a microcontroller usually means finding it, plugging it into a computer and opening an editor. I wanted to do all of that from my phone, wherever I was, and see what the script prints while it runs.

**To automate tasks.** A board that can type, click and run scripts at set times can take over small repetitive jobs. It works even on a computer where nothing can be installed, because the computer only sees a keyboard.

**The core idea** came from [aloualou56](https://github.com/aloualou56): host the site locally, on the Pico itself, and be able to run multiple programs from it. The first version of Cyber Angel worked that way. Later I moved the site to a server, so that one page can control several boards. Now a board can host the site again as an option, for [a group of boards without the internet](#boards-that-talk-to-each-other), which was also this idea.

## How it works

The boards call the website. Nothing ever calls a board, so there is no router to configure and no port to open at home.

```mermaid
flowchart LR
    phone["Phone"]
    laptop["Computer"]
    subgraph server["Web server"]
        site["Website<br/>PHP"]
        db[("SQLite")]
        site <--> db
    end
    subgraph home["Any Wi-Fi network"]
        a["Pico 1"]
        b["ESP32"]
        c["Pico 2"]
    end
    pc["Computer it is<br/>plugged into"]
    phone -- "encrypted" --> site
    laptop -- "encrypted" --> site
    a -- "encrypted" --> site
    b -- "encrypted" --> site
    c -- "encrypted" --> site
    a -. "USB keyboard and mouse" .-> pc
```

- **The website is a remote control.** It passes commands and output along. Scripts and Wi-Fi settings are stored on each board.
- **Each board is independent.** A script on one keeps running while you look at another.
- **Commands never arrive late.** If a board is offline, the website refuses the command. A Run can't be saved up and go off hours later.

This is what happens when you press Run:

```mermaid
sequenceDiagram
    actor You
    participant Browser
    participant Website
    participant Pico
    loop every 0.6 s while you watch, every 4 s otherwise
        Pico->>Website: Anything for me? Here is my news.
        Website-->>Pico: Nothing yet
    end
    You->>Browser: Press Run
    Browser->>Website: Run hello.py on this Pico
    Pico->>Website: Anything for me?
    Website-->>Pico: Run hello.py
    Pico->>Website: Started
    Website-->>Browser: Started
    loop while the script runs
        Pico->>Website: New output
        Browser->>Website: Any news?
        Website-->>Browser: New output
    end
```

## A tour

Every screenshot was taken in the project's simulator, which runs the real website code with pretend boards. The names, networks and addresses in them are made up.

### Signing in

A password protects the whole site, and the owner can invite other people. The winged figure is ASCII art, drawn live on the graphics card.

![The sign-in screen, white on black](images/sign-in.png)

### Scripts and the live console

The right side has the files on the selected board and an editor. The left side is that board's console. Scripts can ask questions, as `hello.py` does in the first picture, and you can type single lines of Python straight to the board.

When a script fails, the console highlights the error with the right line number. Clicking it opens the script at that line:

![A failed script, with the Python error highlighted in the console](images/error.png)

### Graphs

When a script prints numbers, the console can draw them while it runs. Every value gets its own line and scale.

![Three values of a running script, drawn as lines above the console](images/graph.png)

### Buttons

A script can ask for its own controls. When it prints `buttons: on, off, blink, speed 1-10`, the console shows three buttons and a slider, and pressing one tells the script. That makes a phone a remote control for whatever the board is wired to.

![A script with three buttons and a slider in the console](images/buttons.png)

### Many languages

Scripts can be Python, Arduino sketches, C with the Pico SDK, JavaScript, TypeScript, Lua, BASIC, Forth or keystroke scripts (DuckyScript). The board translates them to Python by itself, so nothing has to be compiled or flashed. Programs can also be put together from blocks, without typing:

![A program made of blocks: a button switches the light and tells another board](images/blocks.png)

Small examples show what each language can do:

![The examples, with buttons to show one language at a time](images/examples.png)

### Timers

A script can run at a time on chosen days, or again and again. The board keeps its own timers, so they work with every browser closed.

![Two timers for a script: weekdays at 07:30 and every 30 minutes](images/timers.png)

### Several boards

Every board has a name, and the list shows which are online and what they are running. Here one is idle, one is busy and one has just been unplugged. One script can also be started on several boards at once.

![The Picos page with three boards: online, running a script, and offline](images/picos.png)

### Trying the wiring

Before writing a script you can switch a pin, read a button, measure a voltage, or look for connected sensors and screens.

![One pin switched on, and a small screen found on two wires](images/wiring.png)

### Adding a board

A new board is paired with a code that works once, for 15 minutes. An installer puts the software on the board and trades that code for a key that only this board has.

![A one-time pairing code](images/pairing.png)

### Wi-Fi

Wi-Fi is handled the way a phone does it: search, join, and remember networks. The board tries a new network and goes back to the old one if that fails.

![The Wi-Fi page with connection details and nearby networks](images/wifi.png)

### Signed-in devices

Every signed-in browser is listed and can be signed out from here. Changing the password signs out all the others. This page also shows the whole angel, without the console in front of her.

![The Account page, with the whole angel from her wings to the hem of her robe](images/account.png)

The panel can be dark too, always or when the device is:

![The Scripts page in its dark look, white on black](images/dark.png)

### Accounts for other people

The owner invites someone with a link that works once. That person picks a name and a password, and adds their own boards. Nobody sees the boards, scripts or console of anyone else.

![The Account page of the owner, with an invited person and a new invitation link](images/people.png)

### On a phone

The same page adapts to a phone and can be added to the home screen, where it opens like an app.

![Four phone screens: scripts, editor, console and boards](images/phones.png)

## Boards that talk to each other

Boards near each other can form a group that needs no router and no internet. They send each other short messages, for example from a button on one board to a lamp on another. ESP32 boards use **ESP-NOW**, a way to send small packets straight from one radio to another. A Pico doesn't have it, so one board can also make a Wi-Fi network of its own that the others join.

That board can host the whole panel too. A phone joins its Wi-Fi, opens `http://192.168.4.1`, and controls every board of the group.

```mermaid
flowchart LR
    phone["Phone"] -- "Wi-Fi of the group" --> host["One board: makes the Wi-Fi<br/>and has the website"]
    host <-- "Wi-Fi of the group" --> pico["Pico"]
    host <-- "ESP-NOW" --> esp["ESP32"]
```

- **Every language can do it**, blocks too. In Python, `boards.send("lamp on")` is enough.
- **Timers work without the internet.** The phone tells the board the time when it opens the page, and the boards tell each other.
- **A script may change a board's Wi-Fi address.** The board joins again by itself, and the group still knows it.
- **The connection can be tested** from the Picos page: how fast each board answers, and over which radio.

![The panel on a board, with two others nearby that answered in a few milliseconds](images/nearby.png)

Every message is encrypted and signed, and a recorded one is useless later. It is an option in the installer. So far it is tested with simulated boards only.

The idea of hosting the site on the board is from [aloualou56](https://github.com/aloualou56).

## BadUSB: the board as a keyboard

Computers trust keyboards. A USB device that says it is a keyboard can start typing immediately, with no driver and no question asked. In security this is called **BadUSB**, and the best-known tool of this kind is the USB Rubber Ducky.

Cyber Angel runs scripts in the same language, DuckyScript 1, as well as Python scripts that control the keyboard, mouse and media keys. This one opens Notepad and types a message:

![A DuckyScript file that opens Notepad and types a message](images/keystrokes.png)

I use it for automation. It also shows clearly why an unknown USB device is a risk, and why companies restrict which ones may be connected.

**Used responsibly:** the project includes only harmless examples, such as opening Notepad, opening a website, locking the screen and moving the mouse. It has no attack scripts and nothing that hides what it does. It is meant only for computers you own or have permission to test.

## Security

The website can make a board type on a computer, so a stranger must never be able to send it a command.

- **Every message is encrypted and signed** by the project itself, on top of whatever the web address provides.
- **Changed messages are refused**, and a recorded message can't be sent a second time.
- **Every board and browser has its own key.** Removing one ends its access and leaves the others alone.
- **Passwords are stored only as a hash**, and guessing is slowed down and then blocked.
- **Accounts are kept apart.** Someone else's board gives the same answer as one that doesn't exist.

```mermaid
flowchart LR
    m["Message"] --> e["Encrypt<br/>AES-256"]
    e --> s["Sign<br/>HMAC-SHA256"]
    s --> n{{"Network"}}
    n --> v{"Signature right?<br/>Recent? Never<br/>seen before?"}
    v -- "yes" --> d["Decrypt<br/>and carry out"]
    v -- "no" --> r["Refuse"]
```

[The security design](docs/security-design.md) covers the details, including what it does not protect against.

## Problems I had to solve

| Problem | Solution |
| --- | --- |
| **The board can only do one thing at a time.** A script with an endless loop would cut it off from the website, and Stop would never arrive. | Before a script runs, a tiny check-in is added to every loop. Lines are never added or moved, so errors still show the right line number. |
| **The board is behind a router nobody can reach.** | The board makes the call and keeps one connection open. It asks often while someone is watching and rarely when no one is. |
| **An update sent over Wi-Fi could break a board nobody can reach.** | The new version is checked before it is used, and it has three minutes to get online. If it fails, the board puts the old version back. A test cuts the power at every step of the swap. |
| **Memory is very small.** A whole file and its encrypted copy don't fit. | Files are encrypted, sent and received in pieces of 1,456 bytes, while scripts keep running. |
| **The board doesn't know the time**, but messages expire after 30 seconds. | Every signed answer includes the website's time. The board corrects itself and tries again. The same clock drives the timers. |
| **An ESP32-C6 can't show up as a USB drive**, so files can't simply be copied to it. | The installer talks to the board's Python console over the cable, sends only the files that changed, and compares checksums at the end. |
| **A bad start-up script could lock you out.** | A script that crashed the board is skipped at the next start. A board that can't get online shows up as a USB drive, so its settings can be repaired. |
| **Scripts found online are often written for MicroPython**, a different Python for the same board. | Small stand-in modules translate the most common MicroPython features, so many of those scripts run unchanged. |

## Testing

The whole system can run on one computer without a server or a board. A simulator starts the real website code and several pretend boards that run the real board software.

337 automated tests run on top of it. Among other things they:

- change, replay and listen in on messages, to check that these attacks fail
- cut the connection, and check that nothing is lost or done twice
- guess passwords until the site locks them out
- sign in as one person and try everything on another's boards, to check that nothing happens
- run several boards at once, to check that they never mix
- compare the encryption with published reference results
- send a broken update to a board, and check that it recovers by itself
- use the page in a real browser, to check that unsaved work is never lost
- open every page at phone sizes, to check that everything fits and every control has a name

## Limits

- **Wi-Fi:** the board supports 2.4 GHz networks only.
- **One script at a time** runs on each board.
- **Most ESP32 chips can't act as a USB keyboard or mouse**, because of how they are built. The S2 and S3 can. I have only tested ESP32 boards in simulation.
- **All languages except Python** are translated to Python on the board. Most everyday scripts work, but not every feature of those languages does, and compiled programs are much faster.
- **Plain `http://` protects the messages but not the page itself.** On an untrusted network the page could be swapped for a fake one, so the site should be served over `https://`. [More about this](docs/security-design.md#what-it-does-not-protect-against).
- **DuckyScript 3** features, such as variables and conditions, aren't supported.

---

The fonts are [Departure Mono](https://departuremono.com) and Jacquard 24, both under the SIL Open Font License. The angel is based on a picture I found online and is not my own artwork; if it is yours, please open an issue and I will credit or remove it. Raspberry Pi is a trademark of Raspberry Pi Ltd, and this project is not affiliated with it.
