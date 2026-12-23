# Contributing to Tribes Reborn

Tribes Reborn is in preview. Right now the most useful thing you can do is
play it and tell us what breaks.

## Reporting bugs and feedback

Open an issue and pick **Bug report** or **Feedback or idea**. The form asks
for what we need, most importantly the **build** (top right of the Game screen's Join tab,
for example "Version 0.1.0-pt1").

- One problem per issue. Search first; a 👍 on an existing issue helps us
  see what matters most.
- Screenshots, short videos and `console.log` (in the game folder) make a
  report much easier to fix.
- "This works differently from the original Tribes 2" is a great report.
  Describe what each one does.

## Crash reports

When the game crashes it saves a report in `MiniDump\<date and time>\` next
to the game and tells you where. **Please don't attach that folder to a public
issue**: a crash dump holds memory from your PC and can contain personal
details. Instead, open an issue describing what you were doing and say that
you have a crash report; we'll reply with a private way to send the zipped
folder.

## Clean-room rule (important)

Tribes Reborn is a clean-room reimplementation. It is built only from our
own work, open-source engine code (Torque 3D, MIT) and what can be observed
by playing the game. To keep it that way:

- **Describe what you see in the game.** Behaviour, timing, looks, numbers you
  measured while playing - all welcome.
- **Don't post or link original Tribes 2 engine source, decompiled or
  disassembled code, or code derived from them** - in issues, comments, pull
  requests or chat. We can't use it, and having it in the project would put
  the project at risk. Posts containing it will be removed.
- Tribes 2's own scripts and data stay with each player's own install; please
  don't upload them here either.

## Code contributions

The preview is a binary release; the source is not public yet. When it is,
this file will explain how to contribute code.
