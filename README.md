# Learn pickleball by playing

A 3D pickleball game you play in the browser. Coach Pip teaches the rules while you play: the serve, the two-bounce rule, the kitchen, faults and side-out scoring.

**Play:** open the GitHub Pages link for this repo (Settings → Pages shows it).

## Modes
- **Play Coach Pip**: single player. Lesson mode moves your player for you and explains every rule; Match mode is full speed.
- **Play a friend**: one player chooses *Start a game* and sends the 5-character code; the other opens the same link, chooses *Play a friend* and enters the code. No accounts needed.

## Controls
- Point at the far court to aim (a white ring shows the target); point at your own side to move.
- Left click: Drive. Right click: Dink. Middle click or Shift+click: Lob.
- Keys: Space/J Drive, K Dink, L Lob, arrows/WASD move, F full screen, P pause.

## How two-player works
The two browsers connect directly (WebRTC) using the free PeerJS signalling service. The host's browser runs the match and streams it to the friend, who sees it mirrored from their own baseline. A few strict school or office networks block direct connections; if joining never completes, try a different network or a phone hotspot.

Single file: `index.html` (three.js and PeerJS load from public CDNs).
