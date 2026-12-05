Constellation Dive
Name: Savio Abraham John
Round: VIT-Stellar Web & Tech, Junior Core Recruitment, Round 1
Chosen task: Task 3, Build an event-themed game
Event theme: Celestial Dive (overnight stargazing event)
Summary
Constellation Dive is a memory game about stargazing. A constellation glows on screen for a few seconds. Then its lines disappear and fake stars are added around it. The player must click the real stars in the correct order before time runs out.
How to play
Press Start diving.
Memorise the constellation shown. The timer shows "Memorise" during this phase.
When the lines vanish, click or tap the real stars in order (star 1, then 2, and so on).
A wrong click costs 3 seconds.
Press H (or the Hint button) to briefly show the shape again. It costs 10 points.
Finish all 4 constellations to win. Use Try again / Play again to restart.
Scoring: +10 per correct star, plus a time bonus (2 points per second left) when a constellation is finished. Your best score is saved in your browser.
Levels: Cassiopeia, Orion (simplified), The Big Dipper, Scorpius (simplified). Later levels have more stars and more fake stars. The shapes are simplified for gameplay and are not exact star maps.
How to run
No installation is needed.
Download or clone this repository.
Double-click `index.html` to open it in any modern browser (Chrome, Edge, Firefox, Safari).
It works on desktop (mouse) and on phones (tap).
Technology stack
HTML, CSS and JavaScript in a single file (`index.html`)
HTML Canvas for drawing the sky
No libraries, frameworks or build step
Features implemented
Clear objective and instructions on the start screen
Controls: mouse click, touch tap, and the H key for hints
Live feedback: score, level, countdown timer, red ring on wrong clicks, glowing stars and gold lines for correct ones
Four levels with increasing difficulty
Restart and replay after winning or losing
Best score saved with `localStorage`
Responsive canvas that resizes with the window
Verification
I played all four levels in the browser, checked that wrong clicks reduce the timer, that running out of time shows the game-over screen, that hints cost points, and that the restart button resets the score and level.
Known limitations
Constellation shapes are simplified and not astronomically accurate.
No sound.
Fake stars are placed randomly, so a level can occasionally feel easier or harder than another run.
Best score is stored only in the current browser.
Screenshots
![Gameplay screenshot](screenshot.png)
Credits
All code and visuals are original, with no external images, audio, libraries or assets. Fonts are the browser's built-in system fonts.
Constellation names come from the real constellations used in stargazing.
I used an AI assistant (Claude by Anthropic) to help write and explain the code, and I reviewed it so I can explain how it works.
