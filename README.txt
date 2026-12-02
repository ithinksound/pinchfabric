PINCH THE FABRIC (Quest 3)
==========================

A piece of striped fabric hangs from a clothing rail in an empty room.
It moves like real cloth.

  - Pinch the fabric anywhere and move your hand: lift it up, pull it
    down, swing it sideways. It folds and stretches.
  - Pinch with BOTH hands to stretch it out between them.
  - Open your fingers: it drops and swings back on the rail.
  - Touch it without pinching: your finger pushes the fabric.
  - You hear a soft rustle when it moves.
  - Left stick: walk. Right stick: turn. Controllers: trigger = pinch.

ON A COMPUTER (Live Server)
  Drag the fabric with the mouse. Good for showing it on the projector.

ON THE QUEST 3
  Put the folder online (app.netlify.com/drop or GitHub Pages), open the
  link in the Meta Quest Browser and press VR. The fabric is right in
  front of you, within arm's reach. Hand tracking on, controllers down.

TRY CHANGING (in index.html, the line with fabric="...")
  color      the main color, for example #1F4E79
  stripe     the stripe color (also the color of the sheen)
  stiffness  12 = woven cotton. 4 = stretchy jersey. 20 = stiff canvas.
  wind       0 = still air, 1 = a breeze
  rings      how many rings hold it on the rail (2 = only the corners)
  width, length   size in meters, for example width: 0.8; length: 2

  A second fabric: copy the fabric line. Each fabric hangs on the rail,
  so make them narrower (width: 0.7) so both fit.

HOW IT WORKS (for class)
  The fabric is a grid of points joined by invisible strings.
  Every frame, about 90 times a second:
    1. every point keeps moving the way it was moving, and gravity
       pulls it down a little
    2. the strings pull the points back to their length, many times
       (that number is "stiffness")
    3. points that hit the floor, the rail or your finger are pushed out
  Then the grid you see is reshaped to match the points. Your pinch just
  holds one point exactly where your fingertip is.

IF IT STUTTERS ON THE HEADSET
  Lower stiffness (8), or close other browser tabs.

FILES
  index.html       The room, the rail, the fabric physics, and walking.
  quest-hands.js   Reads your hands. You don't need to change it.
