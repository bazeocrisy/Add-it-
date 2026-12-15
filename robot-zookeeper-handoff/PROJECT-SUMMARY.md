# Project summary: Robot Zookeeper Academy

Paste this into a new chat so it understands the project.

## What we are doing
I'm a parent. My daughter is in 3rd grade and her class is learning to program the **Sphero RVR+** robot (said "rover plus") with blocks in the free **Sphero Edu** app. Her teacher sent home a 3-page study guide: *"Sphero RVR+ Comprehensive Study Guide: RVR+ Blocks Lessons 1–7 and Zookeeper Challenges 1–10."* It's in the attached PDF, both as photos and typed out.

The guide is written above a 3rd-grade reading level, and I had never heard of RVR+ or block coding. So we turned the guide into a fun, interactive study app that:
- teaches her as if she knows nothing yet, in kid-friendly words, with pictures,
- puts a **?** button beside **every question** that explains the answer in detail (why the right answer is right and why each wrong answer is wrong),
- has a beginner "Start here" section for both of us: what Sphero, RVR+, blocks, programs and sensors are.

## Where it lives
- **Live app (claude.ai artifact, private to me until I share it):** https://claude.ai/artifact/UHG78JTWSE6wwitpbQTEiQ
- **Source file:** `robot-zookeeper.html` (attached). It is one self-contained HTML file with no build step and no libraries; only Google Fonts load from outside. It works by opening the file in a browser.
- **GitHub:** repo `bazeocrisy/Add-it-`, branch `claude/intelligent-ramanujan-16ivaa`, file `robot-zookeeper.html`. Not merged to main yet. The same repo also holds my other kids' learning apps ("Add It!" and "Chris's Learning Club").

## What's in the app
- **Home:** a zoo-themed map (warm savanna colors, drawn giraffe and RVR+ robot), star count (3 stars per station, 27 total) and big buttons.
- **Start here: what is all this?** The big idea; a tap-the-numbers robot diagram (headlights, back lights, treads, color sensor, light sensor, IR sensors, IMU, battery); 5 illustrated steps for how kids program it; 18 starter words with pictures.
- **9 stations**, one per section of the guide. Each has 3 tabs:
  1. **Learn:** one-at-a-time cards with simple words, block pictures, tips and drawings, plus "Read to me" (device text-to-speech).
  2. **Try it:** an interactive demo for each station:
     - 1 Heading: tap a heading and the robot drives that way.
     - 2 Wait vs. continue: talking then driving, or talking while driving.
     - 3 Color event: pick a color and speed; fast speed overshoots the tile.
     - 4 IR: follow/evade, high/low intensity, a box that blocks the signal.
     - 5 Loop X times: watch a loop count draw a square.
     - 6 Light sensor: slide into a cave; "if inside a loop" vs. "if checks once."
     - 7 Max-speed variable: keep the high score.
     - 8 Run Challenges 1, 2 and 5: square, triangle, star.
     - 9 Trashcans counter (Challenge 9) and crash meter (Challenge 8).
  3. **Quiz:** 6–9 multiple-choice questions per station, with choices shuffled. A wrong answer gives a clue and she tries again. Stars count only first-try answers.
- **Robot playground:** tap to add blocks (roll, drive forward, spin, delay, lights, sound, loop), change their settings, press Run, and watch the robot draw its path. 5 missions plus free play: monkey, giraffe, panda behind you, zoo square (Challenge 1), star habitats (Challenge 5).
- **Quick self-check:** the guide's 6 questions; say your answer, then tap ? for the model answer.
- **Robot words:** 61 words (starter and all), each with a ?, some with pictures, plus search.
- **Big review game:** 12 random questions from all stations.
- **For grown-ups:** how to use it and what the guide leaves out.

## How the code is organized (inside the one HTML file)
- `PICS` / `CARDPIC`: inline SVG drawings, and which learn card shows which drawing.
- `U`: the 9 stations. Each has `cards` (h, p[], tip, blocks[]), a `demo` name and a `quiz`. Quiz items look like `{q, c[choices], a(index), h(clue), ex[explanation paragraphs], why[per-choice reason or null]}`.
- `CHECK`: the self-check questions. `WORDS`: `[word, short, longer, "start"?, picKey?]`.
- Views are routed by the URL hash: `#start-here`, `#station-1` … `#station-9`, `#playground`, `#self-check`, `#words`, `#review`, `#grown-ups`.
- `DEMOS`: the Try-it demos. `arena()` is the top-down robot simulator (heading 0 = up). `playView()` is the playground and its missions.
- Progress is saved in `localStorage` under key `rvr-zoo-v1`, on that device only.

## Things we weren't sure about
- Challenge 2: is "120 cm" each side of the triangle or the whole way around? (Ask the teacher.)
- Sounds and speak blocks probably play from the tablet or computer, not the robot.
- The block pictures and playground blocks are simplified; the real Sphero Edu blocks look a bit different.
- We don't know the test format (vocabulary, predicting what code does, or building programs).

## Ideas for next steps
- Add it to my GitHub Pages site (merge the branch) so she can open it on her tablet.
- Match the quizzes to the real test once we know its format.
- Add more "predict what the robot does" questions, or photos of the real robot and app.
