# Pseudocode

The whole visit to AETERNUM, from the first picture to the last button, written down like code. It is **not** the source code. It is shortened, it does not run, and it only says **what** happens, not how it is built.

For the thinking behind the special parts, read [the logic](logic.md).

## How to read it

| Word | Meaning |
|---|---|
| `WHEN` | something happens, mostly because of the visitor |
| `WHILE` | goes on as long as this is true |
| `IF` / `ELSE` | one way or the other |
| `FOR EACH` | the same for everything in a list |
| `DO name()` | a step with a name, so that other parts can ask for it |
| `//` | a remark |

## The parts

1. [Opening the door](#1-opening-the-door)
2. [Walking](#2-walking)
3. [Back in time](#3-back-in-time)
4. [The cave](#4-the-cave)
5. [The tunnel](#5-the-tunnel)
6. [From room to room](#6-from-room-to-room)
7. [The Gothic hall](#7-the-gothic-hall)
8. [An antique](#8-an-antique)
9. [Glass and iron](#9-glass-and-iron)
10. [The white hall and the sea](#10-the-white-hall-and-the-sea)
11. [The trees](#11-the-trees)
12. [Every screen, every visitor](#12-every-screen-every-visitor)

---

## What all parts know

```text
visit
    way       how far the visitor has scrolled, from the first hall to the last tree
    rooms     which rooms are ready to be entered
    piece     the antique in the visitor's hands, or none
    motion    on or off

rooms, in this order
    white hall, cave, tunnel, Gothic hall, glass and iron, white hall again, sea with trees

WHEN way changes
    every part looks at it and changes its own picture, light or words
    // nobody keeps a clock, so walking back undoes everything
```

<sub>Used by every part below</sub>

---

## 1. Opening the door

```text
DO open()
    show a still picture of the hall
    fill a thin line while the rooms arrive, the hall first

    WHEN all rooms are ready OR it takes too long OR the visitor scrolls
        IF the hall is ready
            put the real hall in the place of the picture
            let the camera sink from the vault to eye level

WHEN the visitor begins to scroll
    write the name, letter by letter
    then write the line below it
```

<sub>Next: [2. Walking](#2-walking) · Prompt: [The opening](prompts.md#3-the-opening) · Logic: [The first seconds](logic.md#2-the-first-seconds)</sub>

---

## 2. Walking

```text
WHILE the visitor scrolls
    move the camera along the way, softly
    draw only the rooms that can be seen

    FOR EACH text
        IF its place on the way is reached    let it appear
        IF its place is behind the visitor    let it go

    IF an antique is near
        walk a little slower
        turn the view towards it, then look ahead again

    IF the next room is not ready yet
        wait at the end of this one, without its text

WHEN the mouse moves
    turn the view a tiny bit with it
```

<sub>Before: [1](#1-opening-the-door) · Used in all rooms from [4](#4-the-cave) to [11](#11-the-trees) · Prompt: [The idea](prompts.md#1-the-idea) · Logic: [One number for everything](logic.md#1-one-number-for-everything)</sub>

---

## 3. Back in time

```text
WHILE the visitor scrolls through the first hall
    let the name go
    show the year of today, alone in the middle
    count it down: single years, then centuries, then thousands of years
    take the sun away
    bring the dark closer, from the far end to the visitor

WHEN the year is 7000 BCE
    the screen is black
    change the hall for the cave      // the only jump of the whole walk
```

<sub>Before: [2](#2-walking) · Next: [4. The cave](#4-the-cave) · Prompt: [Back in time](prompts.md#4-back-in-time) · Logic: [Years that run backwards](logic.md#3-years-that-run-backwards)</sub>

---

## 4. The cave

```text
a spark
the spark becomes a fire
the fire shows the walls, the painted animals and the clay jar

WHILE the visitor goes deeper
    leave the warm light behind
    let the floor become water
    show daylight in a narrow gap

WHEN the visitor reaches the gap
    climb the steps out of the cave      // part 5
```

<sub>Before: [3](#3-back-in-time) · Next: [5. The tunnel](#5-the-tunnel) · In this room: [the first antique](#8-an-antique) · Prompts: [The fire](prompts.md#5-the-fire), [The way out](prompts.md#6-the-way-out)</sub>

---

## 5. The tunnel

```text
FOR EACH window on the sunny side
    send a beam across the passage, in the colours of its glass

WHILE the visitor walks
    pass the torches and candles
    pass the oil lamp
    go straight through the beams

WHEN the stairs begin
    enter(Gothic hall)      // part 6
```

<sub>Before: [4](#4-the-cave) · Next: [6. From room to room](#6-from-room-to-room) · In this room: [the second antique](#8-an-antique) · Prompt: [The tunnel](prompts.md#7-the-tunnel)</sub>

---

## 6. From room to room

```text
DO enter(next room)
    IF the visitor is still far away
        show a small view of the next room in the opening ahead
    ELSE
        let the real room take over, so that nobody notices

    climb the stairs, without a cut
    stop drawing the old room once it is out of sight

WHEN the visitor walks back
    the same in the other direction
```

<sub>Called by: [5](#5-the-tunnel), [7](#7-the-gothic-hall), [9](#9-glass-and-iron) · Prompt: [The stairs](prompts.md#8-the-stairs) · Logic: [The next room in the doorway](logic.md#6-the-next-room-in-the-doorway)</sub>

---

## 7. The Gothic hall

```text
FOR EACH window on the sunny side
    lay its picture on the floor
    send a pale beam through the hall

WHILE the visitor walks
    pass the jewelled cup
    pass the painted book on the other side
    come closer to the bright opening at the end

WHEN the stairs begin
    enter(glass and iron)      // part 6
```

<sub>Before: [6](#6-from-room-to-room) · Next: [8. An antique](#8-an-antique) or [9. Glass and iron](#9-glass-and-iron) · In this room: the third and the fourth antique · Prompt: [The Gothic hall](prompts.md#9-the-gothic-hall)</sub>

---

## 8. An antique

```text
antiques = clay jar, oil lamp, jewelled cup, painted book, glass lamp, star globe

WHEN one of them is near
    show its name and its age above it

WHEN it is pressed
    visit.piece = this one
    hold the walk
    darken the room
    bring the piece to the visitor, with one turn on the way
    open its card: story, year, material, size, price

WHILE it is open
    IF the visitor drags OR uses the arrow keys    turn the piece
    IF "Enquire" is pressed                        begin a message about this piece

WHEN it is closed
    put the piece back on its stand
    visit.piece = none
    light the room and let the walk go on
```

<sub>Can happen in: [4](#4-the-cave), [5](#5-the-tunnel), [7](#7-the-gothic-hall), [9](#9-glass-and-iron), [10](#10-the-white-hall-and-the-sea) · Prompt: [The antiques](prompts.md#10-the-antiques) · Logic: [Picking up an antique](logic.md#9-picking-up-an-antique)</sub>

---

## 9. Glass and iron

```text
WHILE the visitor walks
    FOR EACH string of lamps
        IF the visitor is close enough    light it
        ELSE                              leave it dark
    show the whole hall again in the polished floor
    pass the glass lamp

WHEN the stairs begin
    enter(white hall)      // part 6
```

<sub>Before: [7](#7-the-gothic-hall) · Next: [10. The white hall and the sea](#10-the-white-hall-and-the-sea) · In this room: [the fifth antique](#8-an-antique) · Prompt: [Glass and iron](prompts.md#11-glass-and-iron) · Logic: [Lamps that wake up](logic.md#8-lamps-that-wake-up)</sub>

---

## 10. The white hall and the sea

```text
the hall of the beginning, now in a clear morning      // the visitor knows this place

WHILE the visitor walks through it
    pass the star globe
    bring the last arch closer

WHEN the visitor goes through the arch
    leave the floor and glide over the water
    turn the morning into evening, slowly
```

<sub>Before: [9](#9-glass-and-iron) · Next: [11. The trees](#11-the-trees) · In this room: [the last antique](#8-an-antique) · Prompt: [The white hall and the sea](prompts.md#12-the-white-hall-and-the-sea)</sub>

---

## 11. The trees

```text
WHILE the visitor glides on
    let eleven trees grow out of the sea, the outer ones first
    let coloured glass drift through the sky
    FOR EACH tree
        IF it is the highest one    leave its frame empty
        ELSE                        fill its frame with pieces of the glass

WHEN ten frames are full
    write the last line

WHEN "Back to the start" is pressed
    run the whole way back to the first hall
```

<sub>Before: [10](#10-the-white-hall-and-the-sea) · Back to: [1](#1-opening-the-door) · Prompt: [The trees](prompts.md#13-the-trees)</sub>

---

## 12. Every screen, every visitor

```text
IF the screen is narrow
    put the antiques closer to the way
    show an open piece above its card
    look wider at the end, so that all the trees fit
ELSE
    show an open piece on the left, its card on the right

IF motion is off
    show the walk as a row of still views

IF the computer is slow
    draw a little softer
IF nobody moves anything
    draw less often

IF one room does not arrive
    go on without it
IF there can be no 3D at all
    keep the first picture and all the words
```

<sub>Changes how every part looks · Logic: [Good manners](logic.md#11-good-manners)</sub>
