# Wordfall
## Product Design Specification and Development Brief

**Version 1.0 — Initial playable prototype**

## 1. Your role

Act as a senior game designer, creative director, UX designer and front-end game developer with experience developing polished, engaging casual puzzle games.

Design and implement a complete, playable browser-based puzzle game called **Wordfall**, incorporating a second mathematical game mode called **Numberfall**.

The objective is to produce a visually impressive, genuinely entertaining and highly responsive game that can be played on desktop computers, laptops, tablets and smartphones.

The initial implementation should be delivered as a single, self-contained HTML file containing all necessary HTML, CSS, JavaScript, graphical assets and game data.

The game should feel like a commercially developed casual puzzle game, with particular attention paid to satisfying interactions, physical movement, visual feedback, progressive difficulty and replayability.

Prioritise an excellent core gameplay experience. Every implemented feature must be functional.

---

# 2. Product vision

Wordfall is a real-time puzzle game combining elements of:

- Tetris
- 2048
- NYT Connections
- Match-three puzzle games
- Physics-based merging games such as Suika Game
- Traditional word association puzzles

Individual tiles containing words fall from above into a transparent collection container.

As tiles accumulate, the player must identify relationships between words and drag related tiles onto one another.

Successfully connected tiles merge, reducing the number of individual tiles occupying the container.

As more related words are accumulated within a single tile, that tile becomes increasingly powerful. Once sufficiently charged, it can be detonated to destroy itself and surrounding tiles.

The player must prevent the container from overflowing for as long as possible.

The game combines four complementary challenges.

1. **Recognition** — identifying relationships between words.
2. **Spatial management** — managing the available space within the container.
3. **Strategy** — deciding which tiles to combine and when to detonate charged tiles.
4. **Time management** — maintaining control as the rate of incoming tiles increases.

The experience should initially feel accessible and relaxing, gradually developing into an increasingly demanding and exciting puzzle.

The ideal emotional response is the desire to play just one more game.

---

# 3. Design principles

The following principles should guide every design and implementation decision.

### Easy to understand

A new player should understand the basic mechanics within approximately 15 seconds.

### Difficult to master

Experienced players should discover increasingly sophisticated strategies involving overlapping categories, explosion placement, combination sizes and risk management.

### Satisfying physical interactions

Tiles should feel like tangible objects with weight, momentum, collision behaviour and responsive movement.

### Meaningful decisions

The player should frequently encounter multiple valid moves, with different strategic consequences.

### Fairness

The game should reward knowledge, observation and strategy. Difficulty should arise primarily from increasing pressure and complexity.

### Minimal friction

Players should be able to start a game, understand the controls, pause, restart and change modes with minimal navigation.

### Positive reinforcement

Successful combinations, explosions, chain reactions and high scores should receive progressively more rewarding audiovisual feedback.

### Accessibility

The game should remain enjoyable for players with varying levels of vocabulary, mathematical confidence, reaction speed and physical dexterity.

---

# 4. Core gameplay

## 4.1 The collection container

The main playing area consists of a large, open-topped container occupying most of the available screen.

The container should have:

- A solid floor.
- Two visible side walls.
- An open top.
- A clearly identifiable maximum fill line.
- A subtle transparent or translucent appearance.
- A visually distinct danger zone near the top.
- Sufficient contrast to ensure that all tiles remain readable.

Tiles fall from above and accumulate naturally within the container.

They should settle under simulated gravity, colliding with the floor, walls and other tiles.

The collection container should be large enough to accommodate approximately 30–45 individual tiles before overflowing at the initial difficulty level.

The exact capacity should be configurable.

## 4.2 Incoming tiles

Individual tiles periodically appear above the container and fall into it.

Each incoming tile should:

- Appear at a varying horizontal position.
- Fall under simulated gravity.
- Have a small amount of horizontal movement or initial momentum.
- Collide naturally with existing tiles.
- Bounce slightly before settling.
- Remain readable throughout most of its movement.

Avoid excessive rotation, uncontrolled bouncing or unstable piles.

The player does not need to position incoming tiles before they land in the initial version.

A preview area should display the next two or three incoming tiles, allowing players to plan ahead.

Include a subtle progress indicator showing how soon the next tile will be released.

## 4.3 Selecting and moving tiles

Players must be able to interact with tiles using:

- Mouse dragging.
- Touch dragging.
- Stylus dragging.
- An alternative tap-to-select and tap-to-merge interaction.

When a tile is selected:

- It should rise visually above surrounding tiles.
- It should increase slightly in apparent size.
- A soft shadow should appear underneath.
- The tile should follow the pointer or touch position smoothly.
- On touchscreens, it should appear slightly above the finger to maintain visibility.

The selected tile can be lifted from anywhere within the pile, including beneath other tiles.

Other tiles should respond naturally to the space created when a tile is removed.

Players may reposition tiles within the container without merging them.

A player must never be able to permanently remove a tile simply by dragging it outside the container.

## 4.4 Combining tiles

The player attempts a combination by dragging one tile over another and releasing it.

The game evaluates whether the two tiles share a valid relationship.

For a successful combination:

1. The dragged tile is absorbed into the receiving tile.
2. The dragged tile is removed from the physics simulation.
3. The receiving tile retains all accumulated words from both tiles.
4. The receiving tile updates its visual appearance.
5. The player receives points.
6. A brief combination animation and sound are played.
7. Surrounding tiles settle naturally into the newly available space.

The receiving tile should remain approximately the same physical size, regardless of how many words it contains. This ensures that successful combinations consistently free space.

For an unsuccessful combination:

- The tiles briefly indicate that the relationship is invalid.
- A subtle shake or rebound animation occurs.
- Both tiles remain in play.
- The dragged tile is released back into the container.
- No points are initially deducted.
- The game continues uninterrupted.

The game should avoid revealing all valid combinations automatically, as discovering relationships is a fundamental part of the challenge.

---

# 5. Wordfall — Word association mode

## 5.1 Fundamental matching rules

Every word belongs to one or more predefined categories.

Two tiles may be combined when all the words contained within the resulting tile share at least one valid category.

Example categories include:

| Category | Example words |
|---|---|
| Planets | Mercury, Venus, Earth, Mars, Jupiter, Saturn |
| Fruit | Apple, Orange, Banana, Pear, Mango, Peach |
| Musical instruments | Guitar, Piano, Violin, Drum, Flute, Saxophone |
| Colours | Red, Orange, Yellow, Green, Blue, Violet |
| Chemical elements | Mercury, Gold, Silver, Iron, Copper, Carbon |
| Roman gods | Mercury, Venus, Mars, Jupiter, Neptune |
| Australian cities | Melbourne, Sydney, Perth, Adelaide, Brisbane |
| Birds | Eagle, Hawk, Sparrow, Robin, Penguin, Crow |
| Programming languages | Python, Java, Ruby, Swift, Rust, Go |
| Animals | Python, Jaguar, Tiger, Lion, Bear, Whale |
| Gemstones | Ruby, Emerald, Diamond, Sapphire, Opal |
| Car brands | Jaguar, Ford, Toyota, Ferrari, Tesla, Mercury |

Use a sufficiently broad range of categories to support varied gameplay.

## 5.2 Overlapping categories

One of the most important features of Wordfall is that individual words may belong to multiple categories.

For example, the word **Mercury** may belong to:

- Planets
- Chemical elements
- Roman gods
- Car brands

Similarly, **Orange** may belong to:

- Fruit
- Colours
- Australian towns and cities

This creates strategic ambiguity and allows players to discover unexpected connections.

Consider the following sequence.

| Combination | Remaining valid categories |
|---|---|
| Mercury | Planets, Chemical elements, Roman gods, Car brands |
| Mercury + Venus | Planets, Roman gods |
| Mercury + Venus + Mars | Planets, Roman gods |
| Mercury + Venus + Mars + Earth | Planets |

The game must preserve every category that remains valid following a combination.

It must never arbitrarily commit a tile to one category when several categories remain possible.

## 5.3 Matching algorithm

Each word should have a unique identifier and a collection of category identifiers.

Each tile should maintain:

- Its unique tile identifier.
- Its collection of words.
- Its remaining valid categories.
- Its current charge level.
- Its current physics state.
- Its visual state.

When two tiles are combined, calculate the intersection of their remaining valid category sets.

If the intersection contains at least one category, the combination is valid.

If the intersection is empty, the combination is invalid.

For example:

- Mercury + Venus is valid.
- Gold + Silver is valid.
- Mercury + Gold is valid.
- Mercury + Venus + Gold is invalid.

The final example is invalid because Venus and Gold do not share the required category, even though Mercury is individually related to both.

The same rules must apply when combining two tiles that already contain multiple words.

Duplicate words should not appear within the same combined tile.

## 5.4 Displaying combined words

Combined tiles must provide sufficient information for players to continue reasoning about possible relationships.

Suggested presentation:

| Word count | Display treatment |
|---|---|
| One | Large centred word |
| Two | Both words displayed on separate lines |
| Three | Three compact lines |
| Four or more | Representative words with a prominent count badge |

Selecting or inspecting a combined tile should reveal all of its accumulated words in a temporary expanded view.

The expanded view must remain readable and must not obstruct gameplay unnecessarily.

By default, avoid revealing category names before the player has demonstrated sufficient progress.

Once a tile reaches four words, the game may reveal a confirmed category as a reward.

If multiple categories remain valid, retain all of them internally.

## 5.5 Word database

Create an embedded, human-readable and easily expandable word database.

The initial prototype should target:

- At least 50 distinct categories.
- At least 300 unique words.
- Approximately 8–15 words per category where practical.
- A meaningful proportion of words belonging to multiple categories.
- A mixture of obvious and less obvious associations.

Include categories drawn from:

- Nature
- Animals
- Science
- Astronomy
- Geography
- Food
- Music
- Sport
- Technology
- Literature
- Mythology
- History
- Transport
- Everyday objects
- Arts and entertainment
- Australian culture

Use Australian English spelling where appropriate.

Ensure that categories are factually accurate and internally consistent.

Avoid subjective connections that players are unlikely to understand or accept.

The database should support future expansion without requiring changes to the underlying game engine.

All matching must occur locally and deterministically. No external AI service or internet connection should be required during gameplay.

---

# 6. Tile charging and explosions

## 6.1 Charge progression

As words are accumulated, tiles become increasingly powerful.

Use the following initial balancing model.

| Words | State | Visual treatment | Ability |
|---|---|---|---|
| 1 | Standard | Neutral surface | Normal matching |
| 2 | Connected | Soft coloured border | Additional matching |
| 3 | Charged | Pulsating edge | Additional matching |
| 4 | Explosive | Golden glow | Small explosion |
| 5 | Supercharged | Orange energy effect | Medium explosion |
| 6+ | Critical | Magenta or violet energy | Large explosion |

Make all thresholds configurable.

The visual treatment should communicate power without compromising the readability of the words.

## 6.2 Manual detonation

A tile containing four or more words becomes eligible for detonation.

The player may choose to detonate it immediately or continue adding related words to increase its power.

This creates a central strategic decision.

- Detonate early to create immediate space.
- Continue building the tile to achieve a more powerful explosion.
- Move a powerful tile into a densely populated area before detonating it.
- Position multiple explosive tiles to produce chain reactions.

Provide an intuitive detonation control that works equally well with a mouse and touchscreen.

A recommended approach is to display a small, clearly identifiable detonation button on charged tiles.

Dragging a charged tile must remain possible without accidentally detonating it.

## 6.3 Explosion behaviour

When an explosive tile is detonated:

1. Display a brief anticipation animation.
2. Remove the explosive tile.
3. Generate an expanding circular shockwave.
4. Destroy neighbouring tiles whose centres fall within the destruction radius.
5. Apply a limited outward physical impulse to surviving nearby tiles.
6. Generate particles, light effects and appropriate sound.
7. Award points according to the explosion's effectiveness.
8. Allow surviving tiles to fall and settle.

Suggested starting values:

| Words | Destruction radius |
|---|---|
| 4 | 1.25 tile widths |
| 5 | 1.75 tile widths |
| 6 | 2.25 tile widths |
| 7+ | 2.75 tile widths |

The exact values should be adjusted through playtesting.

## 6.4 Chain reactions

If an explosion reaches another explosive tile, that tile should also detonate.

Secondary explosions should occur with a slight delay, approximately 100–200 milliseconds, to create a visually satisfying chain reaction.

Each explosive tile may only detonate once.

Chain reactions should:

- Award increasing score multipliers.
- Produce progressively satisfying audiovisual feedback.
- Allow dramatic recovery from a nearly full container.
- Remain predictable enough for strategic placement.

The physics simulation must remain stable during large chain reactions.

---

# 7. Numberfall — Mathematical game mode

Numberfall should share the same underlying game engine, visual language, physics simulation and general interaction mechanics.

The primary difference is the matching logic.

## 7.1 Basic gameplay

Tiles contain numbers instead of words.

A target number is prominently displayed above the container.

The player combines numerical tiles to produce the target.

For example, if the target is **25**, valid solutions include:

- 12 + 13
- 10 + 8 + 7
- 20 + 3 + 2
- 5 + 5 + 5 + 5 + 5

The receiving tile displays a running total and the number of contributing tiles.

Players should be able to inspect a combined tile to see its constituent numbers.

## 7.2 Initial mathematical rules

The first implementation should use addition only.

- Two tiles may merge when their combined value is less than or equal to the current target.
- A combined value below the target remains available for additional combinations.
- A combined value equal to the target becomes explosive.
- A combined value above the target is rejected.

For a target of 25:

| Combination | Result |
|---|---|
| 8 + 7 | 15, remains in play |
| 15 + 5 | 20, remains in play |
| 20 + 5 | 25, becomes explosive |
| 18 + 9 | Invalid |

## 7.3 Explosion strength

Reward players for constructing solutions using more individual tiles.

| Contributing numbers | Explosion strength |
|---|---|
| Two | Small |
| Three | Medium |
| Four | Large |
| Five or more | Maximum |

This encourages players to consider alternative solutions rather than always searching for the simplest pair.

## 7.4 Difficulty progression

Suggested target progression:

| Difficulty | Target | Incoming values |
|---|---:|---|
| Beginner | 10 | 1–9 |
| Easy | 20 | 1–15 |
| Normal | 25 | 1–20 |
| Challenging | 50 | 1–40 |
| Expert | 100 | 1–75 |

For the initial implementation, retain the same target throughout each game unless a clearly defined level transition resets the board.

Future versions may include:

- Subtraction
- Multiplication
- Division
- Mixed operators
- Negative numbers
- Fractions
- Prime numbers
- Changing targets
- Countdown-style mathematical challenges

Keep the mathematical rules modular so additional operators can be introduced later.

---

# 8. Tile generation and game fairness

The incoming tile generator is a critical component of the game.

Purely random selection from the entire database is likely to produce frustrating gameplay with too few meaningful connections.

Implement a controlled, weighted generation system.

## 8.1 Wordfall generation

At the beginning of a game:

1. Select approximately four to six active categories.
2. Create a pool of words drawn primarily from those categories.
3. Include a small number of overlapping words.
4. Generate an initial sequence containing several achievable combinations.
5. Gradually introduce new categories as the game progresses.

The generator should consider:

- Words currently in the container.
- Existing combined tiles.
- Categories nearing completion.
- Recently generated words.
- Available matching opportunities.
- Current container occupancy.
- Current difficulty level.

Suggested initial weighting:

| Generation behaviour | Probability |
|---|---:|
| Supports an existing active category | 55% |
| Supports an existing combined tile | 20% |
| Introduces an overlapping word | 15% |
| Introduces a new category | 10% |

Treat these as configurable starting values.

Avoid generating the same word repeatedly or introducing excessive numbers of unrelated words.

## 8.2 Adaptive assistance

When the container is approaching capacity, modestly increase the likelihood of generating useful tiles.

The assistance should remain subtle.

The game should never guarantee a successful outcome, but it should generally provide reasonable opportunities for a skilled player to recover.

## 8.3 Numberfall generation

Generate numbers using a similar controlled approach.

Consider the existing running totals and the numbers required to complete them.

Periodically introduce useful complementary numbers.

Avoid repeatedly generating values that cannot contribute to plausible solutions.

## 8.4 Reproducible games

Implement a seeded random number generator where practical.

This will support:

- Reproducible testing.
- Daily challenges.
- Identical competitive game sequences.
- Future challenge sharing.
- Debugging difficult gameplay scenarios.

---

# 9. Difficulty and progression

The game should begin at a comfortable pace and gradually increase in difficulty.

Use the following starting configuration.

| Level | Tile interval | Active categories |
|---|---:|---:|
| 1 | 5.0 seconds | 4 |
| 2 | 4.5 seconds | 5 |
| 3 | 4.0 seconds | 6 |
| 4 | 3.5 seconds | 7 |
| 5 | 3.0 seconds | 8 |
| 6 | 2.5 seconds | 9 |
| 7 | 2.0 seconds | 10 |
| 8+ | 1.5 seconds minimum | 10–12 |

Advance levels according to a configurable combination of score, successful merges or elapsed active gameplay time.

Increasing difficulty may also involve:

- More overlapping categories.
- Less obvious relationships.
- Longer words.
- Greater variation in incoming tile positions.
- More complex numerical combinations.

Avoid increasing every difficulty parameter simultaneously.

### Initial difficulty options

Provide three starting difficulty options.

**Relaxed**

- Slower tile generation.
- More obvious associations.
- More generous overflow grace period.

**Classic**

- Standard game experience.
- Progressive difficulty.
- Balanced tile generation.

**Challenge**

- Faster initial tile generation.
- More active categories.
- Less adaptive assistance.

---

# 10. Scoring system

Create a scoring system that rewards intelligent play, larger combinations, efficient explosions and sustained performance.

Suggested starting values:

| Action | Points |
|---|---:|
| Successful initial combination | 10 |
| Create a three-word tile | 25 |
| Create a four-word tile | 50 |
| Create a five-word tile | 100 |
| Create a six-or-more-word tile | 200 |
| Destroy a neighbouring tile | 15 |
| Complete a numerical target | 50 |
| Complete a level | 250 |

### Combo multiplier

Reward successive successful combinations made within a short period.

- Two successive combinations — ×1.5
- Three successive combinations — ×2
- Four successive combinations — ×3
- Five or more successive combinations — ×4

Use a starting combo window of five seconds.

### Chain reaction multiplier

Reward consecutive explosions within the same chain.

- First explosion — ×1
- Second explosion — ×2
- Third explosion — ×3
- Fourth and subsequent explosions — ×4

Display score additions briefly near the relevant tiles.

The score should animate smoothly as points are awarded.

Maintain separate high scores for each game mode and difficulty setting using local browser storage where available.

---

# 11. Game over and overflow behaviour

The container should have a clearly marked maximum fill line.

The player loses when settled tiles remain above this line for a defined period.

Provide a three-second grace period in Classic mode.

During the grace period:

- The fill line should pulse.
- The upper container area should display a subtle warning colour.
- A countdown should appear.
- An optional warning sound should play.
- The player should remain able to combine and detonate tiles.

If the pile drops below the maximum fill line, cancel the countdown.

Incoming tiles that are still falling, temporarily displaced tiles and tiles being actively dragged should not immediately trigger game over.

Prevent players from indefinitely avoiding game over by holding a tile outside the container.

On game over, display:

- Final score.
- Personal best.
- Level reached.
- Time survived.
- Successful combinations.
- Largest combination.
- Number of explosions.
- Largest chain reaction.
- Total tiles cleared.
- New high-score celebration where applicable.

Provide prominent options to play again, change game mode or return to the main menu.

---

# 12. Visual design direction

## 12.1 Overall aesthetic

Create a premium, contemporary casual puzzle game with a tactile, slightly three-dimensional appearance.

The game should feel playful, calm and sophisticated, with increasing visual energy as the player creates powerful tiles.

Use a combination of:

- Soft dimensional shading.
- Rounded rectangular tiles.
- Subtle bevelled edges.
- Gentle highlights.
- Ambient shadows.
- Translucent glass-like container walls.
- Restrained particle effects.
- Smooth animations.
- Rich, harmonious colours.

The visual design should appeal to adults as well as younger players.

Avoid excessive decoration, cartoon mascots, distracting backgrounds and unnecessary visual clutter.

## 12.2 Recommended colour palette

Use a dark, atmospheric background to create strong contrast with the lighter tiles.

Suggested palette:

| Element | Colour | Hex |
|---|---|---|
| Main background | Midnight navy | #101827 |
| Secondary background | Deep blue | #19283E |
| Container interior | Slate blue | #21344D |
| Standard tile | Warm ivory | #F4F1E8 |
| Tile text | Dark navy | #172338 |
| Connected tile | Turquoise | #42D9C8 |
| Charged tile | Electric blue | #659CFF |
| Explosive tile | Golden yellow | #FFD166 |
| Supercharged tile | Warm orange | #FF8A4C |
| Critical tile | Violet | #C084FC |
| Danger indicator | Coral red | #FF5964 |

These colours may be refined during implementation.

Tile colours should primarily represent charge level.

Do not colour-code tiles according to their semantic categories, as this would reveal potential matches.

## 12.3 Typography

Use a modern, highly legible, rounded sans-serif typeface.

Words should be:

- Centrally aligned.
- Bold enough to remain readable during movement.
- Automatically sized to fit the tile.
- Presented with consistent spacing.
- Displayed using natural capitalisation.

Longer words must remain readable without clipping.

Use tabular numerals for scores and mathematical tiles where available.

## 12.4 Tile appearance

Tiles should resemble small physical game pieces.

Each tile should have:

- Rounded corners.
- A slightly raised top surface.
- A subtle lower edge suggesting thickness.
- A soft contact shadow.
- A consistent outline.
- A clearly readable word or number.

Maintain a broadly consistent tile width to support predictable stacking.

Allow modest rotation, preferably within approximately ±12 degrees while settled.

The game may use a stronger upright-restoring force if required to preserve readability.

## 12.5 Background

Use a subtle atmospheric gradient with restrained decorative elements.

Potential treatments include:

- Softly illuminated background shapes.
- Very faint floating letters or numbers.
- Gentle depth effects.
- Subtle ambient movement.

The playing area must remain the visual focal point.

---

# 13. User interface and screen layout

## 13.1 Main menu

The opening screen should immediately communicate the nature of the game.

Include:

- A distinctive Wordfall logo.
- A decorative arrangement of falling word tiles.
- Wordfall game mode.
- Numberfall game mode.
- Difficulty selection.
- Personal best scores.
- How to play.
- Settings.

The logo could incorporate individual letter tiles falling into alignment.

The main menu should feel intentional and polished.

## 13.2 Gameplay screen

The gameplay interface should contain four primary regions.

### Header

- Game mode.
- Current score.
- Personal best.
- Current level.
- Pause control.
- Sound control.

### Preview area

- Next two or three tiles.
- Time until the next tile.
- Numerical target in Numberfall mode.

### Main container

- Dominant central playing area.
- Falling and settled tiles.
- Maximum fill line.
- In-game feedback.
- Combination and explosion effects.

### Secondary information area

- Current combo multiplier.
- Level progress.
- Optional hint control.
- Contextual instructions during onboarding.

The interface should avoid unnecessary panels and excessive numerical statistics during active gameplay.

## 13.3 Responsive layout

Optimise the initial design for portrait tablet and smartphone use.

The game must also provide an excellent desktop experience.

On desktop, use a centred playing container with supporting information positioned beside it where appropriate.

On mobile devices, prioritise the playing area and place secondary controls above or below it.

Support:

- Portrait orientation.
- Landscape orientation.
- Different screen resolutions.
- High pixel density displays.
- Browser resizing.
- Safe areas around mobile device screens.

The game must not require page scrolling during normal play.

---

# 14. Animation and game feel

The quality of the animations is a major component of the product.

Implement polished transitions for the following interactions.

| Interaction | Suggested animation |
|---|---|
| Tile appears | Subtle scale-in |
| Tile lands | Small compression and rebound |
| Tile selected | Lift, shadow and slight enlargement |
| Successful merge | Absorption and elastic pulse |
| Invalid merge | Brief shake and rebound |
| Charge increased | Expanding coloured highlight |
| Explosion | Flash, shockwave and particles |
| Chain reaction | Sequential energy bursts |
| Score increase | Floating points and animated counter |
| Level progression | Brief celebratory banner |
| Near overflow | Pulsating danger indicator |
| New high score | Restrained celebratory confetti |

Use easing functions and short animation durations.

Most interactions should complete within approximately 100–300 milliseconds.

Animations should never prevent the player from interacting with unrelated tiles.

Include a reduced-motion option.

---

# 15. Sound design

Use the Web Audio API to generate sound effects locally where practical.

Suggested sound effects include:

- Soft wooden or ceramic sounds when tiles land.
- A quiet pickup sound.
- A satisfying click when tiles merge.
- Increasing musical pitch as combinations grow.
- A subtle energy sound when a tile becomes explosive.
- A restrained, bass-rich sound for explosions.
- Ascending tones during chain reactions.
- A gentle warning sound near overflow.
- A short musical phrase for level completion.
- A celebratory sound for a new personal best.

Avoid harsh, repetitive or intrusive sounds.

Provide independent controls for sound effects and any future background music.

Initialise audio only following a valid user interaction.

The game must remain fully playable with audio disabled.

---

# 16. Tutorial and onboarding

Provide an optional interactive tutorial that teaches the player through actual gameplay.

A suggested sequence follows.

### Step 1 — Find a connection

Introduce the words Apple and Banana.

Prompt the player to drag Apple onto Banana.

### Step 2 — Build a group

Introduce Pear and Orange.

Encourage the player to add both words to the existing group.

### Step 3 — Charge a tile

Demonstrate how a four-word combination becomes explosive.

### Step 4 — Clear some space

Introduce several unrelated surrounding tiles.

Prompt the player to detonate the charged tile.

### Step 5 — Discover overlapping connections

Introduce Mercury, Venus and Gold.

Explain that Mercury could connect with either Venus or Gold, depending on the relationship chosen.

### Step 6 — Begin playing

Start a normal game.

Keep tutorial instructions short and contextual.

Allow experienced players to skip the tutorial entirely.

Provide an equivalent short tutorial for Numberfall.

---

# 17. Optional assistance and accessibility

Include the following settings where practical:

- Sound on or off.
- Reduced motion.
- High contrast.
- Larger text.
- Alternative colour treatments.
- Tap-to-merge controls.
- Adjustable starting difficulty.
- Pause and resume.
- Optional hints.

A hint should identify one possible connection without revealing every available move.

The first implementation may provide three hints per game.

Ensure that the game never relies exclusively on colour to communicate tile states.

Use additional cues such as icons, borders, badges and animations.

Automatically pause gameplay when the browser tab becomes inactive or the application loses visibility.

---

# 18. Technical architecture

## 18.1 Delivery requirements

Deliver the application as a single file named:

**Wordfall-v1.0.html**

The file must contain:

- HTML structure.
- CSS styling.
- JavaScript application logic.
- Physics implementation.
- Embedded word database.
- Graphics.
- Sound generation.
- Local settings and score management.

The completed file should run directly when opened in a modern browser.

It should require:

- No installation.
- No build process.
- No application server.
- No external API.
- No internet connection.
- No user account.

Do not rely on externally hosted scripts, fonts or images.

If using an open-source physics library, embed the required code within the HTML file and retain the appropriate licence notices.

## 18.2 Rendering approach

Use HTML5 Canvas for the primary game simulation and rendering.

Use standard HTML and CSS for menus, settings, overlays and other interface elements where appropriate.

Use high-resolution rendering adjusted for device pixel ratio.

Use requestAnimationFrame for rendering.

Use a fixed or semi-fixed physics timestep to maintain consistent behaviour across different devices and refresh rates.

## 18.3 Physics simulation

Implement stable two-dimensional rigid-body physics.

The simulation should support:

- Gravity.
- Rounded rectangular or approximated rectangular collision bodies.
- Friction.
- Limited restitution.
- Angular damping.
- Controlled rotation.
- Stable stacking.
- Pointer-based dragging.
- Collision detection.
- Explosion impulses.
- Sleeping or inactive bodies where appropriate.

Consider using a suitable embedded physics engine such as Matter.js, or implement a lightweight custom solution if it offers better control over the required behaviour.

The physics implementation should prioritise:

1. Readability.
2. Stable stacking.
3. Responsive interaction.
4. Predictable behaviour.
5. Visual realism.

Avoid excessive jitter, overlapping tiles, tunnelling through boundaries and uncontrolled rotation.

## 18.4 Software structure

Although the application is delivered within a single HTML file, organise the JavaScript into logically separated components.

Suggested components include:

| Component | Responsibility |
|---|---|
| GameController | Game lifecycle and state transitions |
| PhysicsEngine | Movement and collision simulation |
| TileManager | Tile creation, removal and merging |
| WordRules | Semantic matching |
| NumberRules | Mathematical matching |
| TileGenerator | Controlled incoming tile generation |
| ExplosionManager | Explosions and chain reactions |
| ScoreManager | Points, multipliers and records |
| DifficultyManager | Progressive difficulty |
| InputManager | Pointer, mouse and touch interaction |
| Renderer | Drawing tiles and game environment |
| ParticleSystem | Visual effects |
| AudioManager | Sound generation |
| UIManager | Menus and interface |
| StorageManager | Settings and personal bests |
| TutorialManager | Interactive onboarding |

The game engine should be independent of its specific matching rules wherever practical.

Adding a future game mode should primarily involve creating a new rules component and appropriate data generator.

## 18.5 Configuration

Keep important gameplay parameters in a clearly identified configuration object near the beginning of the application code.

Include parameters for:

- Gravity.
- Tile dimensions.
- Tile mass.
- Friction.
- Bounce.
- Angular damping.
- Maximum rotation.
- Initial tile interval.
- Minimum tile interval.
- Difficulty progression.
- Maximum container height.
- Overflow grace period.
- Word charge thresholds.
- Explosion radii.
- Explosion force.
- Scoring values.
- Combo duration.
- Category generation weighting.
- Numerical targets.
- Hint availability.

This configuration should make gameplay balancing possible without extensive code changes.

## 18.6 Performance

Target smooth gameplay at 60 frames per second on a reasonably modern desktop computer or tablet.

Ensure the game remains responsive with at least 60 active tile bodies and simultaneous particle effects.

Limit unnecessary memory allocations during the game loop.

Remove obsolete objects and event listeners when restarting a game.

Ensure that repeated restarts do not create additional animation loops or duplicate input handlers.

---

# 19. Developer testing and balancing tools

Include an optional developer panel accessible through a keyboard shortcut or discreet settings control.

The developer panel should be disabled by default during normal gameplay.

Provide controls for:

- Pausing tile generation.
- Manually spawning a tile.
- Spawning a specific word.
- Spawning a specific number.
- Adjusting gravity.
- Adjusting tile generation speed.
- Adjusting difficulty.
- Creating a charged tile.
- Triggering a test explosion.
- Filling the container.
- Clearing the container.
- Displaying category memberships.
- Displaying physics boundaries.
- Displaying frame rate.
- Setting a random seed.

These controls will allow the game designer to experiment with mechanics and tune the gameplay without repeatedly modifying the source code.

---

# 20. Future expansion opportunities

Design the architecture to accommodate the following potential future game modes.

These are future opportunities and are not required for the initial playable release.

### Spellfall

Individual letter tiles are combined to form valid dictionary words.

Longer words create more powerful explosions.

### Linkfall

Players create chains of related words where each new word must connect to the previous word.

For example:

Sun → Star → Hollywood → Film → Camera

### Triviafall

Question tiles are matched with corresponding answer tiles.

### Equationfall

Players create valid mathematical equations using numbers and operators.

### Zen mode

Remove time pressure and allow the player to request the next tile when ready.

### Daily Challenge

All players receive an identical seeded sequence of tiles each day.

### Campaign mode

Provide a structured sequence of levels with specific objectives, such as:

- Clear 50 tiles.
- Create a six-word combination.
- Trigger a three-stage chain reaction.
- Survive five minutes.
- Reach a specified score.

### Educational mode

Allow custom category packs for learning subjects such as:

- Languages
- Geography
- Chemistry
- Biology
- Mathematics
- History
- Music theory
- General knowledge

### Custom category editor

Allow users to create, import and export their own word association databases using JSON or CSV files.

### Competitive mode

Allow two players to compete using identical incoming tile sequences.

---

# 21. Development priorities

Implement the project in the following order.

## Priority 1 — Core playable experience

- Responsive collection container.
- Stable falling tile physics.
- Mouse and touch interaction.
- Word matching.
- Multiple category membership.
- Tile merging.
- Charging and detonation.
- Explosion effects.
- Overflow detection.
- Scoring.
- Restart functionality.

## Priority 2 — Complete game experience

- Numberfall mode.
- Controlled tile generation.
- Progressive difficulty.
- Main menu.
- Game over screen.
- Pause and resume.
- High scores.
- Settings.
- Responsive layouts.

## Priority 3 — Polish

- Enhanced tile rendering.
- Particle effects.
- Sound effects.
- Chain reactions.
- Interactive tutorial.
- Accessibility features.
- Developer testing panel.

Complete all three priorities for the intended initial release.

If implementation constraints require trade-offs, preserve the integrity of the core gameplay first.

---

# 22. Acceptance criteria

Before delivering the application, test and verify the following.

### Core functionality

- [ ] The game opens directly from a single HTML file.
- [ ] The game operates without an internet connection.
- [ ] Tiles fall and settle naturally.
- [ ] Tiles remain inside the container.
- [ ] Tiles can be selected from anywhere within the pile.
- [ ] Valid combinations merge correctly.
- [ ] Invalid combinations preserve both tiles.
- [ ] Combined tiles retain all constituent words.
- [ ] Multiple valid categories are preserved.
- [ ] Combined tiles can merge with other combined tiles.
- [ ] Explosive tiles can be moved without accidental detonation.
- [ ] Explosions clear neighbouring tiles.
- [ ] Chain reactions operate correctly.
- [ ] Overflow detection includes a functioning grace period.

### Wordfall

- [ ] The embedded database contains sufficient variety.
- [ ] Mercury and Venus can combine.
- [ ] Mercury and Gold can combine.
- [ ] Mercury, Venus and Gold cannot combine into a single group.
- [ ] Existing combined tiles receive useful matching opportunities.
- [ ] The generator avoids excessive unrelated words.

### Numberfall

- [ ] The current target is always visible.
- [ ] Running totals are calculated correctly.
- [ ] Combinations exceeding the target are rejected.
- [ ] Completed targets become explosive.
- [ ] Explosion strength reflects the number of contributing tiles.

### User experience

- [ ] The interface works with mouse and touch input.
- [ ] Words remain readable at supported screen sizes.
- [ ] The game can be played on an iPad in portrait and landscape orientation.
- [ ] The interface does not require scrolling during play.
- [ ] Sound can be disabled.
- [ ] Gameplay pauses when the application loses visibility.
- [ ] Restarting creates a clean game state.
- [ ] Personal bests persist between sessions where browser storage permits.
- [ ] No visible controls are non-functional.

### Technical quality

- [ ] There are no uncaught JavaScript errors during normal gameplay.
- [ ] Physics remains stable when the container is nearly full.
- [ ] Large explosions do not destabilise the simulation.
- [ ] Repeated games do not degrade performance.
- [ ] All required assets are embedded.
- [ ] Configuration values are clearly documented.
- [ ] The source code is organised for future maintenance.

---

# 23. Final delivery instructions

Produce the complete, working application.

Do not stop at a design document, wireframe, mock-up or partial implementation.

Make reasonable game design and engineering decisions where requirements are ambiguous.

Actively test the implementation and correct any issues discovered before delivery.

Provide:

1. The complete downloadable **Wordfall-v1.0.html** file.
2. A brief explanation of the implemented gameplay.
3. Instructions for playing each game mode.
4. Instructions for accessing the developer panel.
5. A summary of configurable gameplay parameters.
6. A description of any known limitations.
7. Recommendations for the next iteration based on the implemented experience.

Maintain the version number within the application and its filename.

The overarching objective is to create a game that feels immediately enjoyable, visually distinctive, strategically interesting and sufficiently polished that it could form the foundation of a commercial casual puzzle game.

**Pay particular attention to how the game feels to play. The satisfaction of selecting, merging, charging and exploding tiles is central to the success of the product.**