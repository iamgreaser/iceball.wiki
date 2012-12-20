Before asking any questions, read the [full read-me here](https://github.com/iamgreaser/buldthensnip/blob/master/docs/READ_THIS_FIRST.txt).

# For programmers
Some requests from Grease & the team:
- Please don't make server launchers (so that there's a minimum barrier of intelligence for entry).
- Please don't release hacks for this game. While someone who wants to create hacks is unlikely to care that we'd rather they didn't, we hope they can understand our reasons for this. Writing hacks requires a degree of skill, whereas using them does not. Usually people will release them to grow their e-peen, but they don't realise that the people that download their hacks will simply say thanks once then forget about them. As an additional deterrent, go and look at MPGH - you can feel your IQ dropping as you read the posts there.

# For everyone else
First off, you have to be able to use the command-line. A quick example of the syntax:

    command argument argument "argument with spaces in it" argument

To run Iceball, get to the directory you extracted it to using `cd`, then run `iceball` on Windows systems, or `./iceball` on Unix systems (check the docs for the correct arguments). If it crashes, check stderr.txt for errors. If you have any questions, use your preferred search engine.

On Windows, you can run Iceball by using the connect-*.bat file, after setting your username in `clsave/pub/user.json`.

# Controls
These may change and be outdated, so check the [full read-me](https://github.com/iamgreaser/buldthensnip/blob/master/docs/READ_THIS_FIRST.txt) before asking questions about them! The controls can also be changed in the controls config file.

W A S D = move/strafe
space = jump
left ctrl = crouch
V = sneak

1 2 3 4 scroll = select tool
arrow keys = select block colour
R = reload gun

M = show map

T = chat ("talk")
Y = teamchat
/ = command

ESC = quit game
F5 = release mouse cursor
F1 = show some debug information

TAB = show names / scores
, = switch teams

Note that there is no weapon select key. This isn't Ace of Jagex.

For each tool, here is what each mouse button does:

    1:   Spade: L = break 1 block, R = dig 3 blocks
    2:   Block: L = place a block, R = sample block colour
    3:     Gun: L = shoot, R = zoom
    4: Grenade: L press = pull the pin, L release = throw

A few notes:
- If you left-click-dig with the spade, you can get blocks back which you can
  build stuff with later.
- Holding the grenade longer does not make it travel further.
  If you want that to happen, try jumping.
- Going to your team's tent ( marked with a + on the map ) allows you to get
  more blocks and grenades.
  - You really should do this instead of just mining through everything.