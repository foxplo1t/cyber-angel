# The security design

[Back to the overview](../README.md)

Whoever controls the website can make a board run any script, and a board can type on the computer it is plugged into. These are the risks I designed for, and the ones that remain.

## What could go wrong

| Risk | Protection |
| --- | --- |
| Someone reads the traffic | Everything between browser, website and board is encrypted with AES-256 |
| Someone changes a message | Every message is signed with HMAC-SHA256; a changed one is refused |
| Someone records a Run and sends it again | Every message carries a random number that works once and a time that expires after 30 seconds |
| Someone passes off an old answer as a new one | The signature of an answer also covers the question it belongs to |
| Someone guesses the password | After five wrong tries at an account that address has to wait, longer each time, and there is a limit for all strangers together. An address that signed in to that account during the last 30 days only has its own limit |
| Someone with an account guesses at another | Tries are counted for each account, so signing in to one's own does not reset them. A name that does not exist gets the same answer, after the same time |
| Someone with an account reaches for another's boards | Every question to the database says whose board, command or device it is about. Someone else's gets the same answer as one that does not exist |
| Someone finds an old invitation | It works once, for 3 days, and can be cancelled. The website keeps only its hash, and the code is in the part of the link that browsers never send |
| Someone fills the server | Invited accounts have limits for boards, waiting commands and console text |
| Someone steals the database | Passwords are stored only as slow, salted hashes. The device keys are readable there, so the folder is kept out of reach of the web |
| A board is lost or stolen | Each board has its own key. Removing the board from the list makes the key useless |
| A command arrives when nobody expects it | Commands are never kept for a board that is offline |
| Someone reaches a new site before its owner | The first password can be set only with a code that is in a file on the server |

## Signing in

The password is encrypted before it leaves the browser, with a key made only for that sign-in. The key for the new device is worked out separately on both sides and is never sent.

```mermaid
sequenceDiagram
    actor You
    participant Browser
    participant Website
    Browser->>Website: Hello
    Website-->>Browser: Public key (X25519, changes twice an hour)
    Browser->>Browser: Make a key pair, work out the shared key
    You->>Browser: Type the password
    Browser->>Website: Own public key and the encrypted password
    Website->>Website: Work out the same shared key
    Website->>Website: Compare the password with its hash
    Website-->>Browser: Signed in
    Note over Browser,Website: Both make this device's key from the shared key
```

## A sealed message

```mermaid
flowchart TB
    key["Key of this device"] --> k1["Encryption key"]
    key --> k2["Signing key"]
    data["Command and data"] --> enc["AES-256 in counter mode"]
    k1 --> enc
    enc --> mac["HMAC-SHA256 over the encrypted data,<br/>the sender, the random number and the time"]
    k2 --> mac
    mac --> out["Sent: encrypted data and signature"]
```

The website checks in this order, and stops at the first failure:

1. Is the sender known, and is the signature right?
2. Is the message at most 30 seconds old?
3. Has this random number never been used before?

Only then is anything decrypted. I used standard, well-studied building blocks and did not invent an algorithm. The way they are combined into messages is specific to this project and has not been reviewed by an outside expert.

## What it does not protect against

- **A fake page on plain `http://`.** The messages are protected on any address, but the page itself is not. Someone who controls the network could deliver a fake page that catches the password. `https://` closes this gap, and the site works on it without changes.
- **The server itself.** The website decrypts messages to pass them on, so whoever controls the server controls the boards.
- **Someone holding a board.** Its key and saved Wi-Fi passwords can be read from its storage. Removing it from the list ends its access to the website, but the Wi-Fi passwords should then be changed.
- **The owner.** The owner can make a password link for any account and so get into it. Whoever holds the owner's password or an open browser of the owner's can too.
- **A known password.** Whoever has it can use every board of that account. Signed-in devices are listed, so an unknown one can be spotted and signed out.

## How it is tested

The tests send messages that were changed, repeated, too old or signed with the wrong key, and check that each is refused. One test records all the traffic of a session and searches it for passwords, keys and script text. Two people with an account each try every call with the other's boards, commands and devices, and nothing may come of it. The encryption is compared with published results from NIST and RFC 7748.

![The list of signed-in devices](../images/account.png)
