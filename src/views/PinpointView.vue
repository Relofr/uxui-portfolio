<template>
    <div class="page-spacer pinpoint">
        <Section sectionTitle="Pinpoint: A Daily Word Game About Meaning" :src="heroPinpoint"
            alt="pinpoint game with three unlocked clues and two guesses sorted by temperature" />

        <Overview title="Project Overview"
            about="Pinpoint is a daily word-guessing game where players find a hidden word using up to six progressively revealed clues. Every incorrect guess unlocks another clue and gets temperature feedback showing how closely it relates to the answer."
            description="Most word games test spelling, letter placement, or vocabulary recall. Pinpoint is about meaning: associations, deduction, and building an answer from incomplete information. The goal was a daily game that's easy to understand but challenging enough to come back to."
            descriptionTwo="I took it on solo, from the first concept through discovery, content design, interaction and visual design, prototyping, development, user testing, and product analytics."
            role="Product Designer & Developer" team="Kyle Hatch (solo)"
            tools="ConceptNet, Datamuse, Google Analytics"
            problem="Players need to make meaningful guesses with very little information, and a wrong guess usually feels like a wasted turn. I wanted every guess, right or wrong, to move the player closer to the answer."
            solution="Six progressively revealed clues paired with semantic temperature feedback, in an interface that keeps every clue and guess visible and puts the most useful information first."
            outcome="Live as a daily game with a 1,000-puzzle preview collection, and gameplay analytics that show how players' guesses relate to each answer, feeding back into clue editing.">
            <ProjectLinks :links="links" />
        </Overview>

        <!-- ============ The problem ============ -->
        <SectionBreak title="The problem" icon="bullseye" />

        <div class="pp-block">
            <h3 class="secondary-heading">Guessing with limited information</h3>
            <p>
                Traditional word games rely on spelling, letter placement, or unrestricted guessing. I wanted to explore
                something closer to how people actually think: making connections between ideas and building
                understanding from partial clues.
            </p>
            <p>That raised a set of player-centered questions that shaped the whole project:</p>
            <ul class="pp-question-list">
                <li v-for="question in challenges" :key="question">{{ question }}</li>
            </ul>
        </div>

        <!-- ============ Principles ============ -->
        <SectionBreak title="Design principles" icon="compass" />

        <div class="pp-block">
            <p class="pp-intro">
                I set these principles early and used them to settle decisions throughout the project, from clue
                writing to layout.
            </p>
            <div class="how-i-work">
                <div v-for="principle in principles" :key="principle.title" class="work-step">
                    <fa :icon="principle.icon" class="work-step-icon" />
                    <h3 class="secondary-heading">{{ principle.title }}</h3>
                    <p>{{ principle.text }}</p>
                </div>
            </div>
        </div>

        <!-- ============ Discovery ============ -->
        <SectionBreak title="Discovery" icon="magnifying-glass" />

        <div class="pp-block">
            <h3 class="secondary-heading">Finding the core loop</h3>
            <p>
                The concept started at the intersection of three ideas: word associations, clues that get more specific
                over time, and hot-and-cold guessing. Combining them produced a simple loop that every design decision
                had to support.
            </p>

            <figure class="pp-diagram" aria-labelledby="loop-caption">
                <ol class="pp-loop">
                    <li v-for="(step, index) in loop" :key="step" class="pp-loop-step">
                        <span class="pp-loop-number">{{ index + 1 }}</span>
                        <span>{{ step }}</span>
                    </li>
                </ol>
                <p class="pp-loop-repeat" aria-hidden="true">
                    <fa icon="rotate-right" /> Steps 2–5 repeat until the puzzle is solved or all six attempts are used
                </p>
                <figcaption id="loop-caption" class="pp-caption">The Pinpoint interaction loop</figcaption>
            </figure>

            <h3 class="secondary-heading pp-subheading">Two sources of information</h3>
            <p>
                Pairing progressive clues with semantic feedback gives players two complementary ways to make progress.
                Clues add new information. Temperature feedback tests the assumptions the player already has.
            </p>
            <div class="pp-pair">
                <div class="pp-card">
                    <span class="label">Clues</span>
                    <h4 class="pp-card-title">Add new information</h4>
                    <p>Each clue narrows the space of possible answers from a new angle.</p>
                </div>
                <div class="pp-card">
                    <span class="label">Temperature</span>
                    <h4 class="pp-card-title">Test what you already believe</h4>
                    <p>Feedback on each guess tells players whether their current line of thinking is getting warmer.</p>
                </div>
            </div>
        </div>

        <!-- ============ Content design ============ -->
        <SectionBreak title="Designing the clues" icon="pen-nib" />

        <div class="pp-block">
            <h3 class="secondary-heading">What makes a clue useful?</h3>
            <p>
                This was the biggest challenge of the project. My early clue-generation experiments produced clues that
                were technically related to the answer but often unhelpful to a player:
            </p>
            <ul class="pp-chips pp-chips-muted">
                <li v-for="problem in clueProblems" :key="problem">{{ problem }}</li>
            </ul>
            <p>
                The challenge wasn't finding related words. It was working out which relationships give a player
                something to act on.
            </p>

            <div class="pp-pair pp-clue-compare">
                <div class="pp-card pp-card-weak">
                    <span class="label"><fa icon="xmark" /> Technically related</span>
                    <p class="pp-clue">Connected to movement</p>
                    <p>True for a duck, but just as true for thousands of other answers. It gives the player nowhere to go.</p>
                </div>
                <div class="pp-card pp-card-strong">
                    <span class="label"><fa icon="check" /> Meaningful</span>
                    <p class="pp-clue">Has webbed feet</p>
                    <p>A recognizable, distinctive feature that immediately narrows the field without giving the answer away.</p>
                </div>
            </div>
            <p class="pp-note">The second clue is an illustrative example of the framework below.</p>

            <h3 class="secondary-heading pp-subheading">A framework for clue quality</h3>
            <p>Over several iterations, I settled on a framework that every puzzle's six clues have to meet:</p>
            <ul class="pp-checklist">
                <li v-for="rule in clueFramework" :key="rule"><fa icon="check" />{{ rule }}</li>
            </ul>

            <div class="pp-callout">
                <h4 class="pp-card-title">Why the first clue matters most</h4>
                <p>
                    The first clue sets the player's initial mental model. If it's too vague, the first guess is a
                    shot in the dark and the game feels frustrating. If it's too specific, there's nothing left to
                    discover. It needs to be meaningful and moderately distinctive, so the first interaction feels
                    approachable.
                </p>
            </div>
        </div>

        <div class="pp-block">
            <h3 class="secondary-heading">Scaling content without losing quality</h3>
            <p>
                A daily game needs hundreds of puzzles at a consistent level of quality. I explored automated
                generation, but judged every step by what it meant for the player.
            </p>

            <figure class="pp-figure">
                <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="chartDatamuse"
                    alt="stacked bar chart of 20 answers showing accepted, needs review, and rejected candidate clues from a Datamuse experiment">
                <figcaption class="pp-caption">
                    Early Datamuse experiment: across 20 answers and 1,457 candidate associations, many answers had more
                    candidates that needed review than were usable as-is.
                </figcaption>
            </figure>

            <p>
                These experiments also showed that a strong association score didn't guarantee a good clue. For
                “duck”, the highest-scoring association came from a different meaning of the word, which would have
                sent players in the wrong direction.
            </p>

            <figure class="pp-figure">
                <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="chartDuck"
                    alt="grouped bar chart comparing quality and validation scores for duck associations">
                <figcaption class="pp-caption">
                    “Dismissed” scored highest on association quality but low once validated in context, likely from
                    cricket, where a batter out without scoring is out for a “duck”.
                </figcaption>
            </figure>

            <p>
                I moved to ConceptNet for more structured relationships between concepts, and narrowed clue generation
                to four relationship types that consistently produced useful clues:
            </p>
            <div class="pp-relations">
                <div v-for="relation in relations" :key="relation.name" class="pp-card">
                    <code class="pp-relation-name">{{ relation.name }}</code>
                    <p>{{ relation.text }}</p>
                </div>
            </div>

            <figure class="pp-figure">
                <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="chartConceptNet"
                    alt="log scale bar chart: 678,241 single-word candidates, 25,952 suitable before clue filtering, 698 with at least six valid candidates">
                <figcaption class="pp-caption">
                    Final ConceptNet generation run: from 678,241 single-word candidates down to 698 answers with at
                    least six valid clue candidates.
                </figcaption>
            </figure>

            <div class="pp-decisions">
                <div class="pp-decision">
                    <span class="label">Decision</span>
                    <h4 class="pp-card-title">Quality over variety</h4>
                    <p>
                        I first required each puzzle to mix relationship types. In practice that forced weaker clues
                        into puzzles just to satisfy a rule, so I changed the process to prioritize clue quality over
                        relationship diversity.
                    </p>
                </div>
                <div class="pp-decision">
                    <span class="label">Decision</span>
                    <h4 class="pp-card-title">Familiar answers stay eligible</h4>
                    <p>
                        I separated answer discovery from clue availability, so familiar, recognizable words could
                        still become answers even when the dataset had incomplete information about them.
                    </p>
                </div>
            </div>

            <figure class="pp-figure">
                <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="chartEditorial"
                    alt="bar chart of populated clues per puzzle in a 1,000-puzzle preview: 92 puzzles with 0 clues and 316 with all 6">
                <figcaption class="pp-caption">
                    Before editorial review, only 316 of the 1,000 preview puzzles had all six clues populated.
                </figcaption>
            </figure>

            <p>
                The resulting 1,000-puzzle preview collection went through an AI-assisted editorial pass to improve
                clarity, grammar, answer variety, and clue quality. Automated generation alone couldn't produce a
                satisfying experience: editorial judgment and user testing filled the gap.
            </p>

            <div class="pp-callout pp-callout-accent">
                <p class="pp-callout-quote">Content quality is part of interaction design.</p>
                <p>A clue can be technically accurate and still create a poor experience.</p>
            </div>
        </div>

        <!-- ============ Interaction design ============ -->
        <SectionBreak title="Interaction design" icon="hand-pointer" />

        <div class="pp-block">
            <h3 class="secondary-heading">Progressive disclosure</h3>
            <p>
                All six clue positions are visible from the start, with locked clues shown as placeholders. Each
                incorrect guess unlocks the next one, so players always know how much information is left.
            </p>

            <div class="pp-two-up">
                <figure class="pp-figure">
                    <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="gameInitial"
                        alt="pinpoint start state with one unlocked clue, Transparent, and five locked clues">
                    <figcaption class="pp-caption">Start: one clue unlocked, five locked</figcaption>
                </figure>
                <figure class="pp-figure">
                    <div class="pp-annotated">
                        <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="gameInProgress"
                            alt="pinpoint in progress with three unlocked clues and two guesses, Legumes marked hot and Protein marked cool">
                        <span v-for="marker in annotations" :key="marker.n" class="pp-marker" aria-hidden="true"
                            :style="{ left: marker.x + '%', top: marker.y + '%' }">{{ marker.n }}</span>
                    </div>
                    <figcaption class="pp-caption">In progress: three clues unlocked after two guesses</figcaption>
                </figure>
            </div>

            <ol class="pp-annotation-legend">
                <li v-for="marker in annotations" :key="marker.n">
                    <span class="pp-marker pp-marker-inline" aria-hidden="true">{{ marker.n }}</span>
                    <span><strong>{{ marker.title }}</strong> {{ marker.text }}</span>
                </li>
            </ol>

            <h4 class="pp-card-title pp-subheading">Key decisions</h4>
            <ul class="pp-checklist">
                <li v-for="decision in disclosureDecisions" :key="decision"><fa icon="check" />{{ decision }}</li>
            </ul>

            <p>
                I also explored layouts that emphasized a single active clue. Showing one clue at a time looked cleaner,
                but it made players remember earlier clues and made it harder to see how clues related to each other.
            </p>
            <div class="pp-pair">
                <div class="pp-card pp-card-weak">
                    <span class="label">Explored</span>
                    <h4 class="pp-card-title">One active clue</h4>
                    <ul class="pp-list">
                        <li>Earlier clues have to be remembered</li>
                        <li>Relationships between clues are hidden</li>
                        <li>Extra navigation between clues</li>
                    </ul>
                </div>
                <div class="pp-card pp-card-strong">
                    <span class="label">Chosen</span>
                    <h4 class="pp-card-title">Every unlocked clue visible</h4>
                    <ul class="pp-list">
                        <li>All information stays in view</li>
                        <li>Patterns between clues are easy to spot</li>
                        <li>A fixed 2 × 3 grid that never shifts</li>
                    </ul>
                </div>
            </div>
            <p>
                Keeping everything visible applies recognition over recall: players build a mental model of the answer
                as the game goes on, without carrying it in their heads.
            </p>
        </div>

        <div class="pp-block">
            <h3 class="secondary-heading">Meaningful feedback</h3>
            <p>
                An incorrect guess should tell the player more than “wrong”. Pinpoint rates every guess on one of four
                temperature levels, based on how semantically related it is to the answer. It describes relatedness,
                not a probability of being correct.
            </p>

            <figure class="pp-diagram" aria-labelledby="temp-caption">
                <div class="pp-product">
                    <div class="pp-temp-head" aria-hidden="true">
                        <span>Label</span><span>Dots</span><span>Meaning</span>
                    </div>
                    <div v-for="level in temperatures" :key="level.name" class="pp-temp-row"
                        :style="{ '--t': level.color, '--t-bg': level.bg }">
                        <span class="pp-pill">{{ level.name }}</span>
                        <span class="pp-dots" :aria-label="`${level.dots} of 4 dots`">
                            <span v-for="dot in 4" :key="dot" class="pp-dot" :class="{ on: dot <= level.dots }"></span>
                        </span>
                        <span class="pp-temp-meaning">{{ level.meaning }}</span>
                    </div>
                </div>
                <figcaption id="temp-caption" class="pp-caption">The four temperature states, recreated from the live game</figcaption>
            </figure>

            <p>Each result combines three signals, so feedback never depends on color alone:</p>
            <div class="pp-signals">
                <div class="pp-card">
                    <span class="pp-signal-number">1</span>
                    <h4 class="pp-card-title">Color</h4>
                    <p>Fast to scan once players learn the scale.</p>
                </div>
                <div class="pp-card">
                    <span class="pp-signal-number">2</span>
                    <h4 class="pp-card-title">Label</h4>
                    <p>Hot, Warm, Cool, or Cold spelled out in words.</p>
                </div>
                <div class="pp-card">
                    <span class="pp-signal-number">3</span>
                    <h4 class="pp-card-title">Dots</h4>
                    <p>Four to one active dots show relative closeness at a glance.</p>
                </div>
            </div>
            <p>
                The same pattern appears in the guess list, the How to Play dialog, and every round, so it becomes a
                visual language players learn through repetition rather than instruction.
            </p>
        </div>

        <div class="pp-block">
            <h3 class="secondary-heading">Prioritizing relevant information</h3>
            <p>
                The guess history is sorted by temperature, not by time. A chronological list is a record of what
                happened. A sorted list shows what's useful right now: the strongest leads sit at the top.
            </p>

            <figure class="pp-diagram" aria-labelledby="sort-caption">
                <div class="pp-pair">
                    <div>
                        <span class="label">Chronological</span>
                        <div class="pp-product pp-guess-list">
                            <div v-for="guess in guessesChronological" :key="guess.word" class="pp-guess"
                                :style="{ '--t': guess.level.color, '--t-bg': guess.level.bg }">
                                <span>{{ guess.word }}</span>
                                <span class="pp-guess-meta">
                                    <span class="pp-pill">{{ guess.level.name }}</span>
                                    <span class="pp-dots">
                                        <span v-for="dot in 4" :key="dot" class="pp-dot" :class="{ on: dot <= guess.level.dots }"></span>
                                    </span>
                                </span>
                            </div>
                        </div>
                    </div>
                    <div>
                        <span class="label">Sorted by temperature (Pinpoint)</span>
                        <div class="pp-product pp-guess-list">
                            <div v-for="guess in guessesSorted" :key="guess.word" class="pp-guess"
                                :style="{ '--t': guess.level.color, '--t-bg': guess.level.bg }">
                                <span>{{ guess.word }}</span>
                                <span class="pp-guess-meta">
                                    <span class="pp-pill">{{ guess.level.name }}</span>
                                    <span class="pp-dots">
                                        <span v-for="dot in 4" :key="dot" class="pp-dot" :class="{ on: dot <= guess.level.dots }"></span>
                                    </span>
                                </span>
                            </div>
                        </div>
                    </div>
                </div>
                <figcaption id="sort-caption" class="pp-caption">
                    The same four guesses, in the order they were made versus sorted by temperature. Illustrative example.
                </figcaption>
            </figure>

            <p>With the strongest guesses on top, players can:</p>
            <ul class="pp-checklist">
                <li v-for="benefit in sortingBenefits" :key="benefit"><fa icon="check" />{{ benefit }}</li>
            </ul>
        </div>

        <!-- ============ User testing ============ -->
        <SectionBreak title="User testing & iteration" icon="users" />

        <div class="pp-block">
            <h3 class="secondary-heading">Testing with real players</h3>
            <p>
                User testing shaped Pinpoint throughout development. I ran sessions to check whether the experience
                worked for people who had never seen it, and used what I learned to adjust clue quality, difficulty
                progression, visual hierarchy, feedback, and interaction patterns.
            </p>

            <h4 class="pp-card-title pp-subheading">What I set out to learn</h4>
            <ul class="pp-question-list pp-question-grid">
                <li v-for="objective in testingObjectives" :key="objective">{{ objective }}</li>
            </ul>

            <template v-if="testingFindings.length">
                <h4 class="pp-card-title pp-subheading">What I observed, and what changed</h4>
                <div class="pp-findings">
                    <div v-for="finding in testingFindings" :key="finding.observation" class="pp-finding">
                        <div>
                            <span class="label">Observation</span>
                            <p>{{ finding.observation }}</p>
                        </div>
                        <fa icon="arrow-right" class="pp-finding-arrow" aria-hidden="true" />
                        <div>
                            <span class="label">Design change</span>
                            <p>{{ finding.change }}</p>
                        </div>
                    </div>
                </div>
            </template>
            <!-- Only visible in local development until testingFindings is filled in -->
            <div v-else-if="isDev" class="pp-placeholder">
                <strong>Placeholder (dev only):</strong> add real testing findings to <code>testingFindings</code> in
                PinpointView.vue. For each one: what you observed and the design change it led to. Optionally add how
                many sessions you ran and how. This block is hidden in production while the list is empty.
            </div>

            <h4 class="pp-card-title pp-subheading">Hypotheses I'm still validating</h4>
            <p class="pp-note pp-note-top">These are design assumptions, not findings.</p>
            <ul class="pp-list pp-hypotheses">
                <li v-for="hypothesis in hypotheses" :key="hypothesis">{{ hypothesis }}</li>
            </ul>
        </div>

        <!-- ============ Visual design ============ -->
        <SectionBreak title="Visual design" icon="palette" />

        <div class="pp-block">
            <div class="pp-brand">
                <div class="pp-brand-text">
                    <h3 class="secondary-heading">An identity built on connection</h3>
                    <p>
                        The logo is six outer nodes connected to a central node. The outer nodes are the six clues and
                        the center is the hidden answer. The nodes sit at different distances from the center, echoing
                        the idea of semantic proximity behind the temperature feedback.
                    </p>
                </div>
                <figure class="pp-diagram pp-logo-diagram" aria-labelledby="logo-caption">
                    <svg viewBox="0 0 240 200" role="img" aria-labelledby="logo-caption">
                        <g class="pp-logo-lines">
                            <line v-for="node in logoNodes" :key="'l' + node.label" x1="120" y1="100" :x2="node.x" :y2="node.y" />
                        </g>
                        <g v-for="node in logoNodes" :key="node.label">
                            <circle class="pp-logo-node" :cx="node.x" :cy="node.y" r="7" />
                            <text class="pp-logo-label" :x="node.x" :y="node.y + node.labelOffset" text-anchor="middle">{{ node.label }}</text>
                        </g>
                        <circle class="pp-logo-center" cx="120" cy="100" r="13" />
                        <text class="pp-logo-label pp-logo-label-center" x="120" y="132" text-anchor="middle">Answer</text>
                    </svg>
                    <figcaption id="logo-caption" class="pp-caption">The logo concept: six clues around one answer</figcaption>
                </figure>
            </div>

            <p>The visual direction combines:</p>
            <ul class="pp-chips">
                <li v-for="item in visualDirection" :key="item">{{ item }}</li>
            </ul>

            <p>
                Visual inspiration came from contemporary daily games, including Fermi, especially its focused layout,
                strong hierarchy, restrained interface, and confident use of color. I took those principles rather than
                its interface, and adapted them to what Pinpoint needs to show at once: a clue grid, attempt progress,
                and a ranked guess history.
            </p>

            <div class="pp-two-up">
                <figure class="pp-figure">
                    <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="gameInitial"
                        alt="pinpoint in dark mode with one unlocked clue">
                    <figcaption class="pp-caption">Dark theme</figcaption>
                </figure>
                <figure class="pp-figure">
                    <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="gameLight"
                        alt="pinpoint in light mode with one unlocked clue, Party Decoration">
                    <figcaption class="pp-caption">Light theme</figcaption>
                </figure>
            </div>
        </div>

        <!-- ============ Accessibility ============ -->
        <div class="pp-block">
            <h3 class="secondary-heading">Designing for accessibility and clarity</h3>
            <p>
                These were deliberate decisions to make the game easier to read and use. I haven't run a formal
                accessibility audit yet, so I'm not claiming WCAG compliance.
            </p>
            <ul class="pp-checklist">
                <li v-for="item in accessibility" :key="item"><fa icon="check" />{{ item }}</li>
            </ul>
        </div>

        <!-- ============ Onboarding ============ -->
        <SectionBreak title="Onboarding & completion" icon="flag-checkered" />

        <Section showDot isColumn compact showImage :src2="howToPlay" sectionTitle="Learn by playing, with help one tap away"
            alt="how to play dialog explaining the objective and the hot, warm, cool, and cold temperature guide"
            contentOne="The main screen is intentionally minimal. Instead of an onboarding sequence, the game starts with the core interaction: one clue and a guess field."
            contentTwo="A contextual How to Play dialog explains the objective, how incorrect guesses reveal more clues, and what each temperature level means."
            contentThree="Experienced players go straight into the puzzle, while first-time players can get support whenever they need it." />

        <Section showDot isColumn compact showImage :src2="gameSolved" sectionTitle="Closure, and a reason to come back"
            alt="solved screen showing the answer Water, a score of 2 out of 6, a shareable result, and copy result and next puzzle buttons"
            contentOne="I designed the end of the game as carefully as the guessing. The completion state shows whether the puzzle was solved, the answer, and how many attempts it took."
            contentTwo="The shareable result sums up the round in colored squares without revealing the answer, so players can share their score without spoiling the puzzle for anyone else."
            contentThree="Copy Result supports sharing, and Next Puzzle gives a clear next step that keeps players engaged without friction." />

        <!-- ============ Analytics ============ -->
        <SectionBreak title="Product analytics" icon="chart-column" />

        <div class="pp-block">
            <h3 class="secondary-heading">Learning from real player behavior</h3>
            <p>
                Launch wasn't the end of the design process. I integrated Google Analytics to collect gameplay data and
                generate graphs of the guesses players make on each puzzle, along with their temperature levels. The
                goal is to find puzzles with ineffective clues, misleading associations, or inconsistent difficulty.
            </p>

            <div class="pp-status-grid">
                <div class="pp-card pp-card-strong">
                    <span class="pp-status pp-status-live"><fa icon="check" /> In place</span>
                    <h4 class="pp-card-title">Per-puzzle guess tracking</h4>
                    <p>Guesses and their temperature levels are collected and graphed for individual puzzles.</p>
                </div>
                <div v-for="item in plannedAnalytics" :key="item.title" class="pp-card">
                    <span class="pp-status">Planned</span>
                    <h4 class="pp-card-title">{{ item.title }}</h4>
                    <p>{{ item.text }}</p>
                </div>
            </div>

            <h4 class="pp-card-title pp-subheading">Questions the data can answer</h4>
            <ul class="pp-question-list pp-question-grid">
                <li v-for="question in analyticsQuestions" :key="question">{{ question }}</li>
            </ul>

            <figure class="pp-diagram" aria-labelledby="dist-caption">
                <div class="pp-chart">
                    <div class="pp-chart-head">
                        <h4 class="pp-card-title">Temperature distribution by puzzle</h4>
                        <span class="pp-status">Illustrative data</span>
                    </div>
                    <ul class="pp-legend" aria-hidden="true">
                        <li v-for="level in temperatures" :key="level.name">
                            <span class="pp-legend-swatch" :style="{ background: level.color }"></span>{{ level.name }}
                        </li>
                    </ul>
                    <div v-for="row in temperatureDistribution" :key="row.puzzle" class="pp-chart-row">
                        <span class="pp-chart-label">{{ row.puzzle }}</span>
                        <div class="pp-chart-bar" role="img" :aria-label="distributionLabel(row)">
                            <span v-for="(level, i) in temperatures" :key="level.name" class="pp-chart-segment"
                                :style="{ width: row.values[i] + '%', background: level.color }"></span>
                        </div>
                        <span class="pp-chart-flag" :class="{ visible: needsReview(row) }">
                            <fa icon="flag" /> Review
                        </span>
                    </div>
                </div>
                <figcaption id="dist-caption" class="pp-caption">
                    A planned view comparing the share of Hot, Warm, Cool, and Cold guesses across puzzles. Puzzles where
                    most guesses are Cold get flagged for editorial review. Placeholder values, not real player data.
                </figcaption>
            </figure>

            <h4 class="pp-card-title pp-subheading">A continuous improvement loop</h4>
            <ol class="pp-loop pp-loop-compact">
                <li v-for="(step, index) in improvementLoop" :key="step" class="pp-loop-step">
                    <span class="pp-loop-number">{{ index + 1 }}</span>
                    <span>{{ step }}</span>
                </li>
            </ol>
            <p>
                Analytics creates a feedback loop between how people actually play and how future puzzles are written,
                so the game keeps improving after launch.
            </p>
        </div>

        <!-- ============ Final design ============ -->
        <SectionBreak title="The final design" icon="star" />

        <div class="pp-gallery">
            <figure v-for="shot in showcase" :key="shot.caption" class="pp-figure" :class="{ 'pp-gallery-wide': shot.wide }">
                <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="shot.src" :alt="shot.alt">
                <figcaption class="pp-caption">{{ shot.caption }}</figcaption>
            </figure>
        </div>

        <!-- ============ Reflection ============ -->
        <SectionBreak title="Reflection & next steps" icon="lightbulb" />

        <div class="pp-block">
            <div class="pp-pair">
                <div>
                    <h3 class="secondary-heading">What this project taught me</h3>
                    <ul class="pp-list">
                        <li v-for="takeaway in takeaways" :key="takeaway">{{ takeaway }}</li>
                    </ul>
                </div>
                <div>
                    <h3 class="secondary-heading">What's next</h3>
                    <ul class="pp-list">
                        <li v-for="next in nextSteps" :key="next">{{ next }}</li>
                    </ul>
                </div>
            </div>
            <p class="lead pp-closing">
                Pinpoint isn't finished, and that's the point. Every puzzle played is new information about what makes a
                clue useful, and I treat the product as something to keep observing, testing, and improving.
            </p>

            <div class="pp-cta">
                <p class="lead">See it for yourself: today's puzzle takes a couple of minutes.</p>
                <ProjectLinks :links="[links[0]]" />
            </div>
        </div>
    </div>
</template>

<script>
import Section from '../components/Section.vue';
import SectionBreak from '../components/SectionBreak.vue';
import Overview from '../components/Overview.vue';
import ProjectLinks from '../components/ProjectLinks.vue';
import heroPinpoint from '../assets/images/pinpoint/hero-pinpoint.webp';
import gameInitial from '../assets/images/pinpoint/game-initial.webp';
import gameInProgress from '../assets/images/pinpoint/game-in-progress.webp';
import gameSolved from '../assets/images/pinpoint/game-solved.webp';
import gameLight from '../assets/images/pinpoint/game-light.webp';
import howToPlay from '../assets/images/pinpoint/how-to-play.webp';
import chartDatamuse from '../assets/images/pinpoint/chart-datamuse-filtering.webp';
import chartDuck from '../assets/images/pinpoint/chart-duck-validation.webp';
import chartEditorial from '../assets/images/pinpoint/chart-editorial-review.webp';
import chartConceptNet from '../assets/images/pinpoint/chart-conceptnet-discovery.webp';

// Temperature colors sampled from the live game
const HOT = { name: 'Hot', dots: 4, meaning: 'Closely related', color: '#f87171', bg: 'rgba(248, 113, 113, 0.16)' };
const WARM = { name: 'Warm', dots: 3, meaning: 'Related', color: '#fbbf24', bg: 'rgba(251, 191, 36, 0.16)' };
const COOL = { name: 'Cool', dots: 2, meaning: 'Loosely related', color: '#22d3ee', bg: 'rgba(34, 211, 238, 0.14)' };
const COLD = { name: 'Cold', dots: 1, meaning: 'Unrelated', color: '#60a5fa', bg: 'rgba(96, 165, 250, 0.16)' };
const TEMPERATURES = [HOT, WARM, COOL, COLD];

// Illustrative guesses for the chronological vs sorted comparison (not real player data)
const GUESSES = [
    { word: 'Protein', level: COOL },
    { word: 'Bread', level: COLD },
    { word: 'Legumes', level: HOT },
    { word: 'Seeds', level: WARM }
];

export default {
    setup() {
        return {
            heroPinpoint, gameInitial, gameInProgress, gameSolved, gameLight, howToPlay,
            chartDatamuse, chartDuck, chartEditorial, chartConceptNet
        };
    },
    data() {
        return {
            isDev: import.meta.env.DEV,
            links: [
                { href: 'https://pinpoint-gg.netlify.app/', label: 'Play Pinpoint', icon: 'play', primary: true },
                { href: 'https://pinpoint-gg.netlify.app/', label: 'pinpoint-gg.netlify.app', icon: 'up-right-from-square' }
            ],
            challenges: [
                'How can players make meaningful guesses with limited information?',
                'How can an incorrect guess still feel productive?',
                'How can semantic similarity be communicated without overwhelming players?',
                'How can clues progressively reduce uncertainty?',
                'How can the interface stay simple while communicating several game states?',
                'How can hundreds of puzzles keep a consistent level of quality?'
            ],
            principles: [
                { icon: 'door-open', title: 'Low barrier to entry', text: 'Players should understand the core interaction without reading instructions first.' },
                { icon: 'comment-dots', title: 'Meaningful feedback', text: 'Every valid guess returns information that helps with the next decision.' },
                { icon: 'layer-group', title: 'Progressive discovery', text: 'Information arrives gradually, so solving feels like discovery.' },
                { icon: 'arrow-trend-up', title: 'Productive failure', text: 'A wrong guess moves the player forward instead of only costing a turn.' },
                { icon: 'eye', title: 'Recognition over recall', text: 'Revealed clues and past guesses stay on screen, so nothing has to be memorized.' },
                { icon: 'feather', title: 'Minimal cognitive load', text: 'Clues, guesses, and feedback come first. Anything competing with them goes.' },
                { icon: 'rotate-right', title: 'Replayability', text: 'A short, satisfying session that’s easy to come back to tomorrow.' }
            ],
            loop: [
                'Show the first clue',
                'The player makes a guess',
                'Measure how related the guess is to the answer',
                'Show the result as temperature feedback',
                'Unlock the next clue if the guess is wrong',
                'Solved, or all six attempts used'
            ],
            clueProblems: [
                'Too vague to guide a guess',
                'Related, but not recognizable',
                'Repetitive or redundant',
                'From a different meaning of the word',
                'Grammatically unnatural',
                'Too revealing, or not revealing enough',
                'Inconsistent in difficulty'
            ],
            clueFramework: [
                'Recognizable, familiar concepts',
                'A meaningful, moderately distinctive first clue',
                'Each clue more useful than the last',
                'Six distinct clues that each add something new',
                'Natural, concise language',
                'One consistent meaning of the answer',
                'No accidental answer leakage',
                '29 characters or fewer per clue'
            ],
            relations: [
                { name: 'HasA', text: 'Physical features and components' },
                { name: 'HasProperty', text: 'Recognizable characteristics' },
                { name: 'UsedFor', text: 'Purpose and function' },
                { name: 'CapableOf', text: 'Actions and capabilities' }
            ],
            // Marker positions are percentages of the in-progress screenshot
            annotations: [
                { n: 1, x: 9, y: 26, title: 'Unlocked clues', text: 'stay visible, so players can compare them at any time.' },
                { n: 2, x: 55, y: 46, title: 'Locked clues', text: 'use a recognizable lock icon and keep their size, so the grid never shifts.' },
                { n: 3, x: 40, y: 55.7, title: 'Attempt dots', text: 'show how many guesses have been used and how many remain.' },
                { n: 4, x: 6, y: 69, title: 'Guess history', text: 'is sorted by temperature, strongest lead first.' },
                { n: 5, x: 6, y: 86, title: 'One input', text: 'is always in the same place, ready for the next guess.' }
            ],
            disclosureDecisions: [
                'Keep every unlocked clue visible at the same time',
                'Use a predictable two-column, three-row grid',
                'Make available and locked clues clearly different',
                'Show how much information remains',
                'Never make players navigate between clues',
                'Keep clue tiles the same size to avoid layout movement'
            ],
            temperatures: TEMPERATURES,
            guessesChronological: GUESSES,
            guessesSorted: [...GUESSES].sort((a, b) => b.level.dots - a.level.dots),
            sortingBenefits: [
                'Spot their strongest guesses immediately',
                'Compare related concepts side by side',
                'Reconsider assumptions that aren’t paying off',
                'See patterns between the clues and earlier guesses',
                'Skip past guesses that didn’t help'
            ],
            testingObjectives: [
                'Do new players understand the game without help?',
                'Does the first clue give enough direction?',
                'Do players understand the temperature feedback?',
                'Do players use earlier guesses to inform the next one?',
                'Do clues become more useful as they unlock?',
                'Do misleading clues frustrate players?',
                'Does finishing a puzzle feel satisfying?',
                'Would players come back for another puzzle?'
            ],
            // TODO(Kyle): add real findings from your testing sessions, e.g.
            // { observation: 'What you saw players do or say', change: 'What you changed in response' }
            testingFindings: [],
            hypotheses: [
                'Sorting guesses by temperature helps players find their strongest lead faster than a chronological list.',
                'Pairing color with a label and dots makes feedback readable for players who can’t rely on color.',
                'A moderately distinctive first clue reduces early frustration more than a broad one.'
            ],
            logoNodes: [
                { label: '1', x: 120, y: 22, labelOffset: -12 },
                { label: '2', x: 196, y: 58, labelOffset: -12 },
                { label: '3', x: 178, y: 158, labelOffset: 22 },
                { label: '4', x: 120, y: 176, labelOffset: 22 },
                { label: '5', x: 52, y: 142, labelOffset: 22 },
                { label: '6', x: 70, y: 62, labelOffset: -12 }
            ],
            visualDirection: [
                'A distinctive serif wordmark',
                'Clean sans-serif interface type',
                'Rounded interactive components',
                'Minimal visual noise',
                'Consistent spacing',
                'A focused game container',
                'Clear interactive states',
                'Color-coded feedback',
                'Light and dark themes'
            ],
            accessibility: [
                'Color is always paired with a text label and a dot indicator',
                'Light and dark themes',
                'Recognizable lock icons for unavailable clues',
                'Consistent interaction patterns from round to round',
                'Clear input and feedback states',
                'Revealed information stays visible',
                'Nothing on screen competes with the clues and feedback'
            ],
            plannedAnalytics: [
                { title: 'Temperature distribution', text: 'The share of Hot, Warm, Cool, and Cold guesses compared across puzzles.' },
                { title: 'Progression by attempt', text: 'How relatedness changes as players unlock more clues.' },
                { title: 'Difficulty comparison', text: 'Attempts needed to solve each puzzle, once completion data is available.' },
                { title: 'Recurring wrong guesses', text: 'Common incorrect guesses per puzzle, to spot misleading clues.' },
                { title: 'Quality monitoring', text: 'A dashboard highlighting puzzles that may need editorial review.' }
            ],
            analyticsQuestions: [
                'Which puzzles consistently produce Cold guesses?',
                'Are players making progress after each new clue?',
                'Which clues may lead players toward unrelated concepts?',
                'Which puzzles are unusually difficult?',
                'Do certain answers produce the same wrong guesses again and again?',
                'Does the temperature feedback match what players intuitively expect?'
            ],
            // Illustrative placeholder values (Hot, Warm, Cool, Cold percentages). Replace with your analytics export.
            temperatureDistribution: [
                { puzzle: 'Puzzle A', values: [34, 30, 22, 14] },
                { puzzle: 'Puzzle B', values: [26, 34, 24, 16] },
                { puzzle: 'Puzzle C', values: [12, 18, 24, 46] },
                { puzzle: 'Puzzle D', values: [30, 28, 26, 16] },
                { puzzle: 'Puzzle E', values: [8, 14, 26, 52] },
                { puzzle: 'Puzzle F', values: [22, 32, 28, 18] }
            ],
            improvementLoop: [
                'Observe player behavior',
                'Identify potential friction',
                'Investigate the puzzle',
                'Revise clues or feedback',
                'Monitor what happens next'
            ],
            showcase: [
                { src: gameInProgress, caption: 'In progress: unlocked clues and temperature-sorted guesses', alt: 'pinpoint in progress with three unlocked clues and two guesses', wide: true },
                { src: gameInitial, caption: 'Start of a puzzle (dark theme)', alt: 'pinpoint start state in dark mode' },
                { src: gameLight, caption: 'Start of a puzzle (light theme)', alt: 'pinpoint start state in light mode' },
                { src: gameSolved, caption: 'Solved, with a shareable result', alt: 'pinpoint solved screen with the answer Water and a score of 2 out of 6' },
                { src: howToPlay, caption: 'How to Play dialog', alt: 'pinpoint how to play dialog with the temperature guide' }
            ],
            takeaways: [
                'Content quality directly shapes usability.',
                'Technically accurate information isn’t always meaningful to people.',
                'A wrong answer can be a useful learning moment.',
                'Information hierarchy should serve the user’s immediate goal.',
                'Progressive disclosure works best when earlier context stays in view.',
                'Automation needs editorial judgment and human testing.',
                'Analytics reveals problems that are hard to predict during design.'
            ],
            nextSteps: [
                'Keep refining puzzle difficulty',
                'Improve clues based on real gameplay',
                'Evaluate how accurate the temperature feedback feels',
                'Look into retention and repeat play',
                'Keep running usability tests',
                'Run a formal accessibility evaluation'
            ]
        }
    },
    methods: {
        needsReview(row) {
            return row.values[3] >= 40;
        },
        distributionLabel(row) {
            const parts = this.temperatures.map((level, i) => `${row.values[i]}% ${level.name}`).join(', ');
            return `${row.puzzle}: ${parts}${this.needsReview(row) ? '. Flagged for review.' : ''}`;
        }
    },
    components: { Section, SectionBreak, Overview, ProjectLinks }
}
</script>

<style lang="less" scoped>
/* ---------- Shared building blocks ---------- */
.pp-block {
    display: flex;
    flex-direction: column;
    gap: var(--space-4);

    > p,
    > ul {
        max-width: 760px;
        margin: 0;
    }
}

.pp-intro {
    margin: 0;
}

.pp-subheading {
    margin-top: var(--space-4);
}

.pp-card-title {
    font-family: var(--font-heading);
    font-size: var(--text-lg);
    font-weight: var(--fw-semibold);
    line-height: 1.3;
    color: var(--color-heading);
    margin: 0;
}

.pp-card {
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
    padding: var(--space-5);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    background-color: var(--color-surface);

    p {
        margin: 0;
    }

    .label {
        display: inline-flex;
        align-items: center;
        gap: var(--space-2);
    }
}

.pp-card-strong {
    border-color: rgba(34, 197, 94, 0.45);

    .label {
        color: #4ade80;
    }
}

.pp-card-weak .label {
    color: var(--color-text-muted);
}

.pp-pair {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-4);
}

.pp-two-up {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-5);
    align-items: start;
}

.pp-figure,
.pp-diagram {
    margin: var(--space-2) 0;

    img {
        display: block;
        width: 100%;
        height: auto;
        border-radius: var(--radius);
        cursor: zoom-in;
    }
}

.pp-caption {
    margin-top: var(--space-3);
    font-size: var(--text-sm);
    color: var(--color-text-muted);
}

.pp-note {
    font-size: var(--text-sm);
    color: var(--color-text-muted);
    margin-top: calc(-1 * var(--space-2)) !important;
}

.pp-note-top {
    margin-top: calc(-1 * var(--space-3)) !important;
}

/* Lists */
.pp-question-list {
    display: flex;
    flex-direction: column;
    gap: var(--space-2);

    li {
        position: relative;
        padding: var(--space-3) var(--space-4) var(--space-3) var(--space-7);
        border-radius: var(--radius);
        background-color: var(--color-surface);
        color: var(--color-text);

        &::before {
            content: '?';
            position: absolute;
            left: var(--space-4);
            top: 50%;
            transform: translateY(-50%);
            display: grid;
            place-items: center;
            width: 22px;
            height: 22px;
            border-radius: 50%;
            background-color: var(--color-accent);
            color: var(--color-ink);
            font-family: var(--font-heading);
            font-size: 0.75rem;
            font-weight: var(--fw-bold);
        }
    }
}

.pp-block > .pp-question-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    max-width: none;
}

.pp-checklist {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-3) var(--space-5);

    li {
        display: flex;
        align-items: baseline;
        gap: var(--space-3);
        color: var(--color-text);

        svg {
            flex: none;
            color: #4ade80;
        }
    }
}

.pp-block > .pp-checklist {
    max-width: none;
}

.pp-list {
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
    padding-left: var(--space-5);
    list-style: disc;

    li::marker {
        color: var(--color-accent);
    }
}

.pp-hypotheses li {
    font-style: italic;
}

.pp-chips {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-2);

    li {
        padding: var(--space-2) var(--space-4);
        border: 1px solid var(--color-border);
        border-radius: 999px;
        background-color: var(--color-surface);
        color: var(--color-text);
        font-family: var(--font-heading);
        font-size: var(--text-sm);
    }
}

.pp-chips-muted li {
    color: var(--color-text-muted);
    text-decoration: line-through;
    text-decoration-color: rgba(248, 113, 113, 0.7);
}

/* Callouts */
.pp-callout {
    max-width: 760px;
    padding: var(--space-5) var(--space-6);
    border-left: 3px solid var(--color-accent);
    border-radius: 0 var(--radius) var(--radius) 0;
    background-color: var(--color-surface);

    p {
        margin: var(--space-2) 0 0;
    }
}

.pp-callout-accent {
    border-left-color: #22c55e;
}

.pp-callout-quote {
    margin: 0 !important;
    font-family: var(--font-heading);
    font-size: var(--text-xl);
    font-weight: var(--fw-semibold);
    color: var(--color-heading);
}

.pp-placeholder {
    padding: var(--space-4) var(--space-5);
    border: 2px dashed #fbbf24;
    border-radius: var(--radius);
    color: var(--color-text);
    font-size: var(--text-sm);
}

/* ---------- Core loop diagram ---------- */
.pp-loop {
    display: grid;
    grid-template-columns: repeat(6, minmax(0, 1fr));
    gap: var(--space-5);
    counter-reset: none;
}

.pp-loop-compact {
    grid-template-columns: repeat(5, minmax(0, 1fr));
}

.pp-loop-step {
    position: relative;
    display: flex;
    flex-direction: column;
    gap: var(--space-3);
    padding: var(--space-4);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    background-color: var(--color-surface);
    color: var(--color-text);
    font-size: var(--text-sm);
    line-height: 1.45;

    /* Arrow to the next step */
    &:not(:last-child)::after {
        content: '';
        position: absolute;
        top: 50%;
        right: calc(-1 * var(--space-5) + 4px);
        width: calc(var(--space-5) - 8px);
        height: 2px;
        background-color: var(--color-accent);
        opacity: 0.6;
    }
}

.pp-loop-number {
    display: grid;
    place-items: center;
    width: 28px;
    height: 28px;
    border-radius: 50%;
    background-color: var(--color-accent);
    color: var(--color-ink);
    font-family: var(--font-heading);
    font-size: var(--text-sm);
    font-weight: var(--fw-bold);
}

.pp-loop-repeat {
    display: flex;
    align-items: center;
    gap: var(--space-2);
    margin: var(--space-4) 0 0;
    font-size: var(--text-sm);
    color: var(--color-accent);
}

/* ---------- Relations, decisions, signals ---------- */
.pp-relations {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: var(--space-4);
}

.pp-relation-name {
    font-family: var(--font-code);
    font-size: var(--text-base);
    font-weight: var(--fw-semibold);
    color: var(--color-accent);
}

.pp-decisions {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-4);
}

.pp-decision {
    padding: var(--space-5);
    border-top: 2px solid var(--color-accent);
    background-color: var(--color-surface);
    border-radius: 0 0 var(--radius) var(--radius);

    p {
        margin: var(--space-2) 0 0;
    }
}

.pp-signals {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: var(--space-4);
}

.pp-signal-number {
    font-family: var(--font-heading);
    font-size: var(--text-2xl);
    font-weight: var(--fw-bold);
    color: var(--color-accent);
    line-height: 1;
}

.pp-clue {
    margin: var(--space-2) 0 !important;
    padding: var(--space-3) var(--space-4);
    border-radius: 10px;
    background-color: #22c55e;
    color: #0a0a0a;
    font-family: var(--font-nav);
    font-size: var(--text-lg);
    font-weight: 500;
    text-align: center;
}

.pp-card-weak .pp-clue {
    background-color: #2a2a2a;
    color: #d4d4d4;
}

/* ---------- Annotated screenshot ---------- */
.pp-annotated {
    position: relative;
}

.pp-marker {
    position: absolute;
    display: grid;
    place-items: center;
    width: 26px;
    height: 26px;
    border: 2px solid var(--color-ink);
    border-radius: 50%;
    background-color: var(--color-accent);
    color: var(--color-ink);
    font-family: var(--font-heading);
    font-size: 0.8125rem;
    font-weight: var(--fw-bold);
    transform: translate(-50%, -50%);
    pointer-events: none; /* clicks reach the zoomable image */
}

.pp-marker-inline {
    position: static;
    flex: none;
    transform: none;
}

.pp-annotation-legend {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-3) var(--space-5);

    li {
        display: flex;
        align-items: flex-start;
        gap: var(--space-3);
        font-size: var(--text-sm);
        color: var(--color-text);
    }

    strong {
        color: var(--color-heading);
    }
}

/* ---------- Product recreations (fixed dark look, like the game) ---------- */
.pp-product {
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
    padding: var(--space-5);
    border: 1px solid #2e2e2e;
    border-radius: 18px;
    background-color: #1f1f1f;
    font-family: var(--font-nav);
}

.pp-temp-head,
.pp-temp-row {
    display: grid;
    grid-template-columns: 90px 90px 1fr;
    align-items: center;
    gap: var(--space-4);
}

.pp-temp-head {
    padding: 0 var(--space-4) var(--space-1);
    font-size: 0.75rem;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #8a8a8a;
}

.pp-temp-row {
    padding: var(--space-3) var(--space-4);
    border-radius: 10px;
    background-color: #121212;
}

.pp-temp-meaning {
    color: #d4d4d4;
}

.pp-pill {
    justify-self: start;
    padding: 2px 12px;
    border-radius: 999px;
    background-color: var(--t-bg);
    color: var(--t);
    font-size: 0.875rem;
    font-weight: 600;
}

.pp-dots {
    display: inline-flex;
    gap: 5px;
}

.pp-dot {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background-color: #4a4a4a;

    &.on {
        background-color: var(--t);
    }
}

.pp-guess-list {
    margin-top: var(--space-2);
}

.pp-guess {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-3);
    padding: var(--space-3) var(--space-4);
    border-radius: 10px;
    background-color: #121212;
    color: #f2f2f2;
    font-weight: 600;
}

.pp-guess-meta {
    display: inline-flex;
    align-items: center;
    gap: var(--space-3);
}

/* ---------- Testing findings ---------- */
.pp-findings {
    display: flex;
    flex-direction: column;
    gap: var(--space-3);
}

.pp-finding {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: center;
    gap: var(--space-4);
    padding: var(--space-4) var(--space-5);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    background-color: var(--color-surface);

    p {
        margin: 0;
    }
}

.pp-finding-arrow {
    color: var(--color-accent);
}

/* ---------- Brand ---------- */
.pp-brand {
    display: grid;
    grid-template-columns: minmax(0, 1.4fr) minmax(0, 1fr);
    align-items: center;
    gap: var(--space-6);
}

.pp-brand-text p {
    margin: 0;
}

.pp-logo-diagram {
    padding: var(--space-4);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    background-color: var(--color-surface);
    text-align: center;

    svg {
        width: 100%;
        max-width: 280px;
        height: auto;
    }
}

.pp-logo-lines line {
    stroke: var(--color-text-muted);
    stroke-width: 2;
}

.pp-logo-node {
    fill: var(--color-heading);
}

.pp-logo-center {
    fill: #22c55e;
}

.pp-logo-label {
    fill: var(--color-text-muted);
    font-family: var(--font-heading);
    font-size: 11px;
}

.pp-logo-label-center {
    fill: #4ade80;
    font-weight: 600;
}

/* ---------- Analytics ---------- */
.pp-status-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: var(--space-4);
}

.pp-status {
    align-self: flex-start;
    display: inline-flex;
    align-items: center;
    gap: var(--space-1);
    padding: 2px 10px;
    border: 1px solid var(--color-border);
    border-radius: 999px;
    font-family: var(--font-heading);
    font-size: 0.75rem;
    font-weight: var(--fw-semibold);
    color: var(--color-text-muted);
}

.pp-status-live {
    border-color: rgba(34, 197, 94, 0.45);
    color: #4ade80;
}

.pp-chart {
    display: flex;
    flex-direction: column;
    gap: var(--space-3);
    padding: var(--space-5);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    background-color: var(--color-surface);
}

.pp-chart-head {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-3);
}

.pp-legend {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-4);
    font-size: var(--text-sm);
    color: var(--color-text);

    li {
        display: inline-flex;
        align-items: center;
        gap: var(--space-2);
    }
}

.pp-legend-swatch {
    width: 12px;
    height: 12px;
    border-radius: 3px;
}

.pp-chart-row {
    display: grid;
    grid-template-columns: 80px 1fr 80px;
    align-items: center;
    gap: var(--space-3);
}

.pp-chart-label {
    font-size: var(--text-sm);
    color: var(--color-text);
}

.pp-chart-bar {
    display: flex;
    gap: 2px;
    height: 22px;
    border-radius: 6px;
    overflow: hidden;
}

.pp-chart-segment {
    height: 100%;
}

.pp-chart-flag {
    display: inline-flex;
    align-items: center;
    gap: var(--space-1);
    font-size: 0.75rem;
    font-weight: var(--fw-semibold);
    color: #fbbf24;
    visibility: hidden;

    &.visible {
        visibility: visible;
    }
}

/* ---------- Gallery & closing ---------- */
.pp-gallery {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-5);
    align-items: start;

    .pp-figure {
        margin: 0;
    }
}

.pp-gallery-wide {
    grid-column: 1 / -1;
    justify-self: center;
    width: min(100%, 760px);
}

.pp-closing {
    margin-top: var(--space-4) !important;
}

.pp-cta {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-4);
    padding: var(--space-5) var(--space-6);
    border: 1px solid var(--color-border);
    border-radius: var(--radius);
    background-color: var(--color-surface);

    .lead {
        margin: 0;
    }

    :deep(.project-links) {
        margin-top: 0;
    }
}

/* ---------- Responsive ---------- */
@media (max-width: 1000px) {
    .pp-loop {
        grid-template-columns: repeat(3, minmax(0, 1fr));
    }

    .pp-loop-compact {
        grid-template-columns: repeat(5, minmax(0, 1fr));
    }

    .pp-loop-step:nth-child(3n)::after {
        display: none;
    }

    .pp-loop-compact .pp-loop-step:nth-child(3n)::after {
        display: block;
    }

    .pp-relations {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .pp-status-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (max-width: 800px) {
    .pp-pair,
    .pp-two-up,
    .pp-decisions,
    .pp-signals,
    .pp-brand,
    .pp-gallery,
    .pp-checklist,
    .pp-annotation-legend,
    .pp-block > .pp-question-grid {
        grid-template-columns: 1fr;
    }

    .pp-loop,
    .pp-loop-compact {
        grid-template-columns: 1fr;
        gap: var(--space-3);
    }

    .pp-loop-step {
        flex-direction: row;
        align-items: center;

        /* Vertical connector on stacked steps */
        &:not(:last-child)::after {
            display: block;
            top: auto;
            right: auto;
            bottom: calc(-1 * var(--space-3));
            left: calc(var(--space-4) + 13px);
            width: 2px;
            height: var(--space-3);
        }
    }

    .pp-status-grid {
        grid-template-columns: 1fr;
    }

    .pp-temp-head,
    .pp-temp-row {
        grid-template-columns: 70px 70px 1fr;
        gap: var(--space-3);
    }

    .pp-finding {
        grid-template-columns: 1fr;
    }

    .pp-finding-arrow {
        transform: rotate(90deg);
    }

    .pp-chart-row {
        grid-template-columns: 64px 1fr;
    }

    .pp-chart-flag {
        grid-column: 2;
        margin-top: calc(-1 * var(--space-2));
    }

    .pp-chart-flag:not(.visible) {
        display: none;
    }

    .pp-marker {
        width: 20px;
        height: 20px;
        font-size: 0.6875rem;
    }

    .pp-marker-inline {
        width: 24px;
        height: 24px;
    }

    .pp-callout {
        padding: var(--space-4) var(--space-5);
    }
}

</style>
