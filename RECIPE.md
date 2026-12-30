## Controls

| Action | Keyboard |
| --- | --- |
| Move and face a direction | `W` `A` `S` `D` or arrow keys |
| Throw a spear (hold longer for a stronger, slower one) | `Space` or `J` |
| Pick up or put down the bell-keeper | `E` or `K` |
| Throw the bell, while carrying the bell-keeper | `Space` or `J` |
| Move between menu buttons | Arrow keys or `W` `A` `S` `D`, or point with the mouse |
| Pick a menu button | `Enter`, `Space` or `J`, or click the button |
| Go back in a menu | `Esc` |
| Pause | `P` or `Esc`, or click the pause button |
| Sound on or off | `M`, or click the speaker button |

## Tools

Claude Code (Opus 5.6 and Fable 5.2, high effort), Antigravity (Nano Banana), Paseo

## Prompt

Make a dreamy medieval action game for the browser, seen from above at an angle on one fixed meadow with a strip of sky.

The rule: a thrown spear flies off and becomes a star at the edge of the screen. After as long as it flew, it comes back in a straight line to wherever the thrower is standing now, and pierces everything on the way.

- Hold the throw button to choose one, two or three steps. Longer flights come back later, wider and stronger.
- Small enemies fall to any spear. Rock giants shrug off everything except a full-length spear on its way back, so the player must stand where the giant is between the star and themselves. Giants walk slowly toward the player, which is how you lure them.
- Show no timer. The star shrinks away for half the wait, twinkles, then grows back for the other half, and a thin thread on the ground shows the exact path. Light up the giant when that path will really pierce it.
- From the third stage, add a frail old bell-keeper to protect. Carrying him slows the player, but only he can throw a heavy bell that returns to him.
- One big star hangs in the sky from the first stage. It is the spear he threw long ago, and it lands in the last fight: silence, slow motion, the hit, a burst, then dawn. If the player misses, it comes again.

Make six stages that each add one idea, get harder gently, and help a little more after each defeat. Teach the first throw, the wait and the first giant one at a time, naming the key first.

Draw flat pastel shapes with thin outlines in a darker shade of each color, no shadows and no glow. Keep cream four-pointed stars only for things that are coming back. Add chiptune music. Build one HTML file with Canvas and Web Audio, with all art, lettering and sound made in code, played by keyboard, in Korean, English, Japanese and Chinese.

## Tips

- `Sim.returnPath` and `Sim.predictHits` decide the drawn thread, the glow on the giant and the real hit. Keep it that way: a preview with its own math will sooner or later lie.
- The path locks a moment before the spear dives (`flareT` in `CONFIG`). Without the lock, the last step the player takes decides everything and the hit feels random.
- An early version made spears weak when caught close to a giant. Bots showed that mashing still could not win without it, so the hidden rule was cut.
- The first lesson failed at first because a pop-up explaining stars covered "stand here". Notices now wait behind lessons and danger warnings.
- A player found the second giant too hard and could not tell when he had three stars. Now three empty sockets fill above the head while the key is held, the giant's chest fills with them, and letting go early names the real count. No lesson may pause the game while the key is down.
- Do not raise speed, enemy count and silence together right after a first lesson. The second giant comes alone and slowly, and the lesson returns after a miss, a hit or three idle seconds.
- "Go to the marked spot" once led players under a giant's fist. Check a suggested spot, and the walk to it, against every attack before showing it.
- If the text says "pick him up when its mouth opens", the mouth has to open. Read the wording and the drawing of each warning side by side.
- Pastel fills barely stand out from a pastel meadow. The dark outline does the work, so every star, thread and enemy has one.
- A single Nano Banana picture set the style. Colors, outline widths and proportions were measured from its pixels, and everything in the game is drawn in code. The picture itself is not in the game.
- Stages, waves and speeds are in `STAGES` and `CONFIG`. To try next: touch controls, a stage with two bell-keepers, or enemies that throw stars of their own at each other.
