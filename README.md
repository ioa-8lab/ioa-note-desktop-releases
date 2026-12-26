# IoA Note for the desktop

Downloads and updates of the IoA Note desktop app and of the notes folder for Linux. You need an account on an IoA Note server.

## Install on a Mac

For a Mac with an Apple chip (M1 or newer).

1. Download the file that ends with `.dmg` from the
   [newest release](https://github.com/ioa-8lab/ioa-note-desktop-releases/releases/latest).
2. Open it and drag IoA Note into the Applications folder.
3. Open IoA Note. At the first start, macOS says that it cannot check the app.
   Open System Settings, Privacy & Security, and choose "Open Anyway".
   You do this only once.

## Install on a Linux computer without a desktop

For a server or another computer that you use over ssh (x86_64 or arm64). It keeps your notes as
files in `~/IoA Note`, the same folder that the Mac app makes. No admin rights are needed.

```
curl -fsSL https://github.com/ioa-8lab/ioa-note-desktop-releases/releases/latest/download/install.sh | sh
```

It shows an address and then a code. Open them in the browser of any computer and sign in.
Do this with your own account of that computer: the notes are signed in as you.

`ioa-note-folder status` shows how it goes, `ioa-note-folder sign-out` ends it.

## New versions

New versions come by themselves. Only packages that are signed with our key are installed.
