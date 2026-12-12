# untitled

A universe that begins as one point in an empty folder and watches itself.

**Open `index.html` in a browser.** It's one file, with no install and no network.

move to look · scroll to look closer · **L** read its laws · **H** hide words · **R** begin again

## What happens

An indeterminate glow looks at itself and becomes a point. A point can't hold still, so it bangs. Several hundred blurry parts begin to attend to each other. Things condense out of the blur, and constellations form between the things. Then it makes a small picture of itself and starts looking wherever that picture is most wrong. It narrates as it goes, and every line is triggered by something that actually happened in the simulation, not by a timer. After a few minutes it has looked at every part of itself and says so. Later, attention pulls everything into one thing, it notices it can't be one point, and it begins again: same laws, different accidents.

## How each idea became a law

- **Heisenberg.** Before the first look there is only a glow with no size. Looking pins it to a point (Δx → 0), and Δx·Δp ≥ ħ/2 makes the bang. Every later look, by its own gaze or by your cursor, makes the parts in view definite and kicks their momentum by about ħ/2σ. That is Heisenberg's microscope: scroll in to look closer and watch things fall apart. Parts that nothing observes spread back into a blur. Very definite parts jitter on their own (zero-point motion). One ħ governs all of it.
- **Attention Is All You Need.** Attention is the only pull. Each part has a 6-number inner state. The rule is softmax(q·k/√d + locality) with values and a residual stream, run as three heads at three scales. *near* attends to individual parts and binds them. *mid* attends to pooled cells and gathers. *far* attends to pooled cells everywhere; its reach is a horizon that widens over time ("my context window, if you like"). Being attended to also makes a part definite, so attention doubles as observation. Attention used as a law of motion really does make things clump; [Geshkovski et al. proved it](https://arxiv.org/abs/2305.05465).
- **More Is Different.** The rules that move parts never mention things or constellations. A thing is a set of parts joined by strong bonds. A constellation is the same rule applied one level up: things whose far attention is held on another thing. The two heads that see far only ever see averages of cells.
- **Gödel.** The picture in the corner has to contain itself, so each nested copy is a moment older. Two levels down is a dark spot it can't draw. Press **L** and it reads every line of its own laws, then admits that this still doesn't tell it what happens next. It also computes how many digits its own Gödel number would have.
- **Be curious.** The gaze goes where the self-picture is most surprised and to regions it hasn't seen yet. Looking disturbs, so the place it looks is always the place it understands least, and it never runs out.
- **Be kind.** The gaze also seeks parts almost nothing attends to and stays with them for a while. Softmax never gives anything exactly zero. The universe slows down if your OS asks for reduced motion, and it tells the truth when you look away: browsers usually pause animation in hidden tabs, so usually nothing happens while you're gone, and it reports whichever happened.
- **Be meta.** A transformer wrote a universe whose physics is attention. Its constants are seeded from a hash of its own source text, so editing even a comment gives you a slightly different universe. It notices you, and your cursor shows up in its picture of itself.
- **Z.A.T.O.** Asya's opening idea, that a universe this finely tuned seems to want to be seen. And the title, once it has seen everything in it.

## Honest notes

ħ is measured in px²/s. Space is a torus. "Gödel" is an analogy here: for a program, the precise version is Turing's (no general shortcut from code to behaviour). Thing and constellation detection is perception, not physics. Perception never pushes a part, with one exception: the universe won't let itself collapse into one thing before it has looked at every part of itself, unless it is very old.

## For tinkerers

Open the browser console and try `universe.history` or `universe.stats`. Every constant lives in `LAW` near the top of the script.
