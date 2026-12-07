<template>
    <CaseStudyLayout>
        <div class="page-spacer pinpoint">
            <Section sectionTitle="Inkling: A Word Game About Meaning" :src="heroPinpoint"
                alt="Inkling game with three unlocked clues and two guesses sorted by temperature, Legumes hot and Protein cool" />

            <!-- 01 Project overview -->
            <section id="overview" class="pp-section pp-section-first" data-section="Overview">
                <span class="label">01 — Project overview</span>
                <Overview title="Six clues, one hidden word" navLabel=""
                    about="Inkling is a daily game where you find a hidden word from up to six clues. Every wrong guess unlocks another clue and tells you how close you were, by meaning rather than letters."
                    description="I designed and built it solo: concept, content design, interaction and visual design, user testing, development, and the analytics I use to improve it after launch. It's live as a daily game with a 1,000-puzzle preview collection in light and dark themes."
                    role="Product Designer & Developer" team="Kyle Hatch (solo)"
                    tools="ConceptNet, Datamuse, Google Analytics">
                    <ProjectLinks :links="links" />
                </Overview>
            </section>

            <!-- 02 The design challenge -->
            <section id="challenge" class="pp-section" data-section="Design challenge">
                <header class="pp-head">
                    <span class="label">02 — The design challenge</span>
                    <h2 class="primary-heading">Making a wrong guess worth something</h2>
                    <p class="lead">
                        Most word games reward spelling or recall. I wanted one where <strong>every guess, right or wrong,
                        moves you closer to the answer.</strong>
                    </p>
                </header>

                <ol class="pp-challenges">
                    <li v-for="(challenge, index) in challenges" :key="challenge.title">
                        <span class="pp-challenge-number">{{ index + 1 }}</span>
                        <h3 class="pp-title">{{ challenge.title }}</h3>
                        <p>{{ challenge.text }}</p>
                    </li>
                </ol>

                <figure class="pp-figure">
                    <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="diagramLoop"
                        alt="core loop for the answer piano: the clue Performing music, the guess Music, Often has pedals, Keyboard, Wooden case, Elephant, then Contains strings. Wrong guesses build understanding, show how close you are, and turn exploration into progress">
                    <figcaption class="pp-caption">
                        The core loop. Clues add new information; temperature feedback tests what the player already believes.
                    </figcaption>
                </figure>
            </section>

            <!-- 03 Research & user testing -->
            <section id="research" class="pp-section" data-section="Research &amp; testing">
                <header class="pp-head">
                    <span class="label">03 — Research &amp; user testing</span>
                    <h2 class="primary-heading">Where the game meets human intuition</h2>
                    <p class="lead">
                        I tested Inkling with players throughout development, focusing on the moments where the game
                        might not match <strong>how people naturally think about words.</strong>
                    </p>
                </header>
                <p>
                    My central question was whether a first-time player could get from the first clue to the answer without
                    help. What I learned fed into clue quality, difficulty, feedback, and layout.
                </p>

                <div v-if="documentedFindings.length" class="pp-findings">
                    <article v-for="item in documentedFindings" :key="item.topic" class="pp-finding">
                        <h3 class="pp-title">{{ item.topic }}</h3>
                        <ol class="pp-finding-steps">
                            <li><span class="label">Observation</span>{{ item.finding.observation }}</li>
                            <li><span class="label">User friction</span>{{ item.finding.friction }}</li>
                            <li><span class="label">Design decision</span>{{ item.finding.decision }}</li>
                            <li><span class="label">Outcome</span>{{ item.finding.outcome }}</li>
                        </ol>
                    </article>
                </div>

                <table v-if="openTopics.length" class="pp-table">
                    <thead>
                        <tr><th scope="col">What I tested</th><th scope="col">Related design work</th></tr>
                    </thead>
                    <tbody>
                        <tr v-for="item in openTopics" :key="item.topic">
                            <td><strong>{{ item.topic }}</strong><br><span class="text-muted">{{ item.question }}</span></td>
                            <td>{{ item.related }}</td>
                        </tr>
                    </tbody>
                </table>

            </section>

            <!-- 04 Designing better clues -->
            <section id="clues" class="pp-section" data-section="Designing clues">
                <header class="pp-head">
                    <span class="label">04 — Designing better clues</span>
                    <h2 class="primary-heading">Related doesn't always mean useful</h2>
                    <p class="lead">
                        <strong>Technically accurate doesn't always mean useful.</strong> My first generated clues were
                        related to their answers, but not in the way players think.
                    </p>
                </header>

                <p>
                    The first clue matters most because it sets the player's mental model. Too vague and the first guess is
                    a shot in the dark; too specific and there's nothing left to discover.
                </p>

                <div class="pp-example" aria-label="Illustrative example of a weak and a strong clue for the answer duck">
                    <div>
                        <span class="label pp-label-muted">Technically related</span>
                        <p class="pp-clue pp-clue-weak">Connected to movement</p>
                    </div>
                    <fa icon="arrow-right" class="pp-example-arrow" aria-hidden="true" />
                    <div>
                        <span class="label pp-label-good">Useful to a player</span>
                        <p class="pp-clue">Has webbed feet</p>
                    </div>
                    <p class="pp-caption pp-example-caption">
                        Illustrative example for “duck”: both are true, but only one narrows the field.
                    </p>
                </div>

                <table class="pp-table">
                    <thead>
                        <tr><th scope="col">What generation produced</th><th scope="col">What players need</th></tr>
                    </thead>
                    <tbody>
                        <tr v-for="row in clueRules" :key="row.before">
                            <td class="text-muted">{{ row.before }}</td>
                            <td>{{ row.after }}</td>
                        </tr>
                    </tbody>
                </table>

                <figure class="pp-figure pp-figure-feature">
                    <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="diagramGeneration"
                        alt="clue generation for the word piano in four steps: find related concepts, build candidate clues, filter and validate, then create a balanced set">
                    <figcaption class="pp-caption">
                        From one word to a set of clues. Illustrative example.
                    </figcaption>
                </figure>

                <figure class="pp-figure pp-figure-feature">
                    <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="chartDuck"
                        alt="grouped bar chart comparing quality and validation scores for duck associations; dismissed has the highest quality score but a low validation score">
                    <figcaption class="pp-insight">
                        <p><span class="label">Investigating</span>Does a strong association score predict a good clue?</p>
                        <p><span class="label">Found</span>“Dismissed” outscored “pond” and “swan” for duck, through a different sense of the word.</p>
                        <p><span class="label">Decision</span>Validate every clue against the intended meaning of the answer.</p>
                    </figcaption>
                </figure>

                <h3 class="secondary-heading">From word associations to structured relationships</h3>
                <p>
                    Datamuse associations were broad but noisy, so I moved to ConceptNet, which describes how concepts
                    relate. I narrowed clues to four relationships players recognize: <strong>features, characteristics,
                    purpose, and abilities</strong> (HasA, HasProperty, UsedFor, CapableOf).
                </p>
                <p>
                    A rule forcing each puzzle to mix relationship types pushed weaker clues in, so I dropped it:
                    <strong>clue quality wins over variety.</strong> I also separated answer discovery from clue
                    availability, so familiar words stayed eligible even when the data about them was thin.
                </p>

                <figure class="pp-figure pp-figure-medium">
                    <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="diagramRelationships"
                        alt="diagram of words connected to a central Inkling mark: piano, keyboard, instrument, keys, music, concert, elephant, animal, sound and trunk">
                    <figcaption class="pp-caption">
                        Words connect to each other in many ways; a good clue uses a connection players recognize. Illustrative example.
                    </figcaption>
                </figure>

                <div class="pp-two-up">
                    <figure class="pp-figure">
                        <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="chartDatamuse"
                            alt="stacked bar chart of accepted, needs review, and rejected candidate clues for 20 answers from a Datamuse experiment">
                        <figcaption class="pp-caption">
                            <strong>Datamuse, 20 answers:</strong> for many answers, more candidates needed review than were
                            usable. Association data alone wasn't enough. Select to enlarge.
                        </figcaption>
                    </figure>
                    <figure class="pp-figure">
                        <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="chartConceptNet"
                            alt="log scale bar chart: 678,241 single-word candidates, 25,952 suitable before clue filtering, 698 with at least six valid candidates">
                        <figcaption class="pp-caption">
                            <strong>ConceptNet:</strong> 678,241 candidates, but only 698 answers with six valid clues.
                            Recognizable answers with enough good clues are rare.
                        </figcaption>
                    </figure>
                </div>

                <figure class="pp-figure pp-figure-feature">
                    <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="chartEditorial"
                        alt="bar chart of populated clues per puzzle in a 1,000-puzzle preview: 92 puzzles with 0 clues and 316 with all 6">
                    <figcaption class="pp-insight">
                        <p><span class="label">Investigating</span>Were generated puzzles ready to play?</p>
                        <p><span class="label">Found</span>Only 316 of 1,000 preview puzzles had all six clues; 92 had none.</p>
                        <p><span class="label">Decision</span>An AI-assisted editorial pass for clarity, grammar, variety, and quality, backed by my own review and testing.</p>
                    </figcaption>
                </figure>

                <p class="pp-note">The four bar charts are content-generation statistics, not player data.</p>
            </section>

            <!-- 05 Interaction design -->
            <section id="interaction" class="pp-section" data-section="Interaction design">
                <header class="pp-head">
                    <span class="label">05 — Interaction design</span>
                    <h2 class="primary-heading">Every guess leaves you knowing more</h2>
                    <p class="lead">
                        Three decisions carry the experience: <strong>keep information visible, make wrong guesses
                        informative, and put the most useful guesses first.</strong>
                    </p>
                </header>

                <div class="pp-split">
                    <div class="pp-split-text">
                        <h3 class="secondary-heading">Revealing information without losing context</h3>
                        <p>
                            All six clue positions are on screen from the start. Locked clues hold their place, so players
                            always know how much is left, and unlocked clues never disappear.
                        </p>
                        <p>
                            I explored showing one active clue at a time. It looked cleaner but made players remember
                            earlier clues and hid how they relate, so <strong>every unlocked clue stays visible</strong>:
                            recognition over recall.
                        </p>
                        <ol class="pp-legend-list">
                            <li v-for="marker in annotations" :key="marker.n">
                                <span class="pp-marker pp-marker-inline" aria-hidden="true">{{ marker.n }}</span>
                                <span>{{ marker.text }}</span>
                            </li>
                        </ol>
                    </div>
                    <figure class="pp-figure">
                        <div class="pp-annotated">
                            <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="gameInitial"
                                alt="Inkling start state with one unlocked clue, Transparent, five locked clues, six attempt dots, and a guess field">
                            <span v-for="marker in annotations" :key="marker.n" class="pp-marker" aria-hidden="true"
                                :style="{ left: marker.x + '%', top: marker.y + '%' }">{{ marker.n }}</span>
                        </div>
                        <figcaption class="pp-caption">The start of a puzzle. The in-progress state is at the top of this page.</figcaption>
                    </figure>
                </div>

                <div class="pp-split">
                    <div class="pp-split-text">
                        <h3 class="secondary-heading">Making every guess meaningful</h3>
                        <p>
                            Each wrong guess is rated by how closely its meaning relates to the answer. It measures
                            relatedness, not the odds of being right, so <strong>a miss still points somewhere.</strong>
                        </p>
                        <p>
                            The same scale appears on every guess and in How to Play, so players learn it by playing rather
                            than reading.
                        </p>
                    </div>
                    <figure class="pp-figure">
                        <div class="pp-product">
                            <div v-for="level in temperatures" :key="level.name" class="pp-temp-row"
                                :style="{ '--t': level.color, '--t-bg': level.bg }">
                                <span class="pp-pill">{{ level.name }}</span>
                                <span class="pp-dots" :aria-label="`${level.dots} of 4 dots`">
                                    <span v-for="dot in 4" :key="dot" class="pp-dot" :class="{ on: dot <= level.dots }"></span>
                                </span>
                                <span class="pp-temp-meaning">{{ level.meaning }}</span>
                            </div>
                        </div>
                        <figcaption class="pp-caption">
                            Color, a label, and dots carry the same message, so feedback never relies on color alone.
                        </figcaption>
                    </figure>
                </div>

                <div class="pp-stack">
                    <h3 class="secondary-heading">Prioritizing relevance over chronology</h3>
                    <p>
                        Guess history is sorted by temperature, not time. A chronological list records what happened; a
                        sorted list shows <strong>your strongest lead first</strong>, ready to build on. It also makes it
                        easier to compare related ideas and drop the ones going nowhere.
                    </p>
                    <figure class="pp-figure">
                        <div class="pp-two-up">
                            <div v-for="list in guessLists" :key="list.label">
                                <span class="label" :class="{ 'pp-label-muted': !list.chosen }">{{ list.label }}</span>
                                <div class="pp-product pp-guess-list">
                                    <div v-for="guess in list.guesses" :key="guess.word" class="pp-guess"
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
                        <figcaption class="pp-caption">The same four guesses, in the order made and sorted. Illustrative example.</figcaption>
                    </figure>
                </div>
            </section>

            <!-- 06 Visual identity & final experience -->
            <section id="visual-identity" class="pp-section" data-section="Visual identity">
                <header class="pp-head">
                    <span class="label">06 — Visual identity &amp; final experience</span>
                    <h2 class="primary-heading">Quiet enough to let the clues lead</h2>
                    <p class="lead">
                        The interface stays out of the way of the clues, and <strong>the identity is built from the game's
                        own structure.</strong>
                    </p>
                </header>

                <div class="pp-split">
                    <div class="pp-split-text">
                        <p>
                            The logo is six nodes around a center: six clues and one hidden answer, at varying distances to
                            echo semantic proximity.
                        </p>
                        <p>
                            A serif wordmark gives the brand character; a clean sans-serif keeps the interface easy to read.
                            Daily games like Fermi inspired the restraint, adapted to Inkling's clue grid and ranked guesses.
                        </p>
                    </div>
                    <figure class="pp-figure pp-logo">
                        <svg viewBox="0 0 240 200" role="img" aria-labelledby="logo-caption">
                            <line v-for="node in logoNodes" :key="'l' + node.label" class="pp-logo-line"
                                x1="120" y1="100" :x2="node.x" :y2="node.y" />
                            <g v-for="node in logoNodes" :key="node.label">
                                <circle class="pp-logo-node" :cx="node.x" :cy="node.y" r="7" />
                                <text class="pp-logo-label" :x="node.x" :y="node.y + node.labelOffset" text-anchor="middle">{{ node.label }}</text>
                            </g>
                            <circle class="pp-logo-center" cx="120" cy="100" r="13" />
                            <text class="pp-logo-label pp-logo-label-center" x="138" y="104" text-anchor="start">Answer</text>
                        </svg>
                        <figcaption id="logo-caption" class="pp-caption">The logo concept: six clues around one answer.</figcaption>
                    </figure>
                </div>

                <figure class="pp-figure pp-figure-medium">
                    <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="gameLight"
                        alt="Inkling in light mode with one unlocked clue, Party Decoration">
                    <figcaption class="pp-caption">The light theme, with the same layout and states as the dark theme above.</figcaption>
                </figure>

                <p>
                    Accessibility shaped these choices: feedback pairs color with words and dots, locked clues use a familiar
                    icon, and both themes keep the same structure. I haven't run a formal accessibility audit yet, so that's
                    on my list rather than a claim.
                </p>

                <p>
                    There's no tutorial to sit through: How to Play opens once, on a first visit. <strong>Help and the ending
                    are designed to be just as light.</strong>
                </p>
                <div class="pp-two-up">
                    <figure class="pp-figure">
                        <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="howToPlay"
                            alt="how to play dialog explaining the objective and the hot, warm, cool, and cold temperature guide">
                        <figcaption class="pp-caption">
                            <strong>How to Play</strong> explains the goal and temperature guide on a first visit and whenever a
                            player asks.
                        </figcaption>
                    </figure>
                    <figure class="pp-figure">
                        <img data-zoomable tabindex="0" loading="lazy" decoding="async" :src="gameSolved"
                            alt="solved screen showing the answer Sea, a score of 1 out of 6, a chart of how everyone did, and play endless, view puzzle and copy result buttons">
                        <figcaption class="pp-caption">
                            <strong>Completion</strong> shows the answer, the score, and how everyone did, with Play Endless
                            as the clear next step and a spoiler-free result to copy.
                        </figcaption>
                    </figure>
                </div>
            </section>

            <!-- 07 Product analytics -->
            <section id="analytics" class="pp-section" data-section="Analytics">
                <header class="pp-head">
                    <span class="label">07 — Product analytics &amp; continuous improvement</span>
                    <h2 class="primary-heading">A product that improves over time</h2>
                    <p class="lead">
                        <strong>Launch started a feedback loop; it didn't end the design.</strong> Google Analytics records
                        every guess and its temperature for each puzzle.
                    </p>
                </header>

                <ol class="pp-loop pp-loop-five">
                    <li v-for="(step, index) in improvementLoop" :key="step">
                        <span class="pp-loop-number">{{ index + 1 }}</span>{{ step }}
                    </li>
                </ol>

                <div class="pp-two-up pp-analytics-lists">
                    <div>
                        <h3 class="pp-title"><span class="pp-status pp-status-live">Collected today</span></h3>
                        <ul class="pp-list">
                            <li>Every guess made on each puzzle</li>
                            <li>The temperature of each guess</li>
                            <li>Per-puzzle graphs of guesses and temperatures</li>
                        </ul>
                    </div>
                    <div>
                        <h3 class="pp-title"><span class="pp-status">Signals worth investigating</span></h3>
                        <ul class="pp-list">
                            <li v-for="signal in signals" :key="signal">{{ signal }}</li>
                        </ul>
                    </div>
                </div>

                <figure class="pp-figure">
                    <div class="pp-chart">
                        <div class="pp-chart-head">
                            <h3 class="pp-title">Temperature distribution by puzzle</h3>
                            <span class="pp-status">Illustrative data</span>
                        </div>
                        <ul class="pp-chart-legend" aria-hidden="true">
                            <li v-for="level in temperatures" :key="level.name">
                                <span class="pp-swatch" :style="{ background: level.color }"></span>{{ level.name }}
                            </li>
                        </ul>
                        <div v-for="row in temperatureDistribution" :key="row.puzzle" class="pp-chart-row">
                            <span class="pp-chart-label">{{ row.puzzle }}</span>
                            <div class="pp-chart-bar" role="img" :aria-label="distributionLabel(row)">
                                <span v-for="(level, i) in temperatures" :key="level.name" class="pp-chart-segment"
                                    :style="{ width: row.values[i] + '%', background: level.color }"></span>
                            </div>
                            <span class="pp-chart-flag" :class="{ visible: worthInvestigating(row) }">
                                <fa icon="magnifying-glass" /> Investigate
                            </span>
                        </div>
                    </div>
                    <figcaption class="pp-caption">
                        A planned comparison view with placeholder values, not real player data. A mostly Cold puzzle is
                        flagged for a closer look, not judged broken: <strong>a cold share is a signal, not proof.</strong>
                    </figcaption>
                </figure>

                <p>
                    When a puzzle stands out, I read its clues alongside the wrong guesses it attracts. If players keep
                    drifting toward the same unrelated idea, that clue is the first candidate for a rewrite, and the next
                    round of guesses shows whether the change helped.
                </p>
                <p>
                    Next, I want to track how relatedness changes as each clue unlocks, and compare difficulty across
                    puzzles once completion data is available.
                </p>
            </section>

            <!-- 08 Reflection -->
            <section id="reflection" class="pp-section" data-section="Reflection">
                <header class="pp-head">
                    <span class="label">08 — Reflection &amp; next steps</span>
                    <h2 class="primary-heading">What Inkling taught me</h2>
                </header>

                <ul class="pp-lessons">
                    <li v-for="lesson in lessons" :key="lesson.title">
                        <h3 class="pp-title">{{ lesson.title }}</h3>
                        <p>{{ lesson.text }}</p>
                    </li>
                </ul>

                <p>
                    I don't think of Inkling as finished. Every puzzle played tells me something new about what makes a clue
                    useful, and that's what I design from next.
                </p>

                <div class="pp-cta">
                    <p class="lead">Today's puzzle takes a couple of minutes.</p>
                    <ProjectLinks :links="links" />
                </div>
            </section>
        </div>
    </CaseStudyLayout>
</template>

<script>
import Section from '../components/Section.vue';
import Overview from '../components/Overview.vue';
import CaseStudyLayout from '../components/CaseStudyLayout.vue';
import ProjectLinks from '../components/ProjectLinks.vue';
import heroPinpoint from '../assets/images/pinpoint/hero-pinpoint.webp';
import gameInitial from '../assets/images/pinpoint/game-initial.webp';
import gameSolved from '../assets/images/pinpoint/game-solved.webp';
import gameLight from '../assets/images/pinpoint/game-light.webp';
import howToPlay from '../assets/images/pinpoint/how-to-play.webp';
import diagramLoop from '../assets/images/pinpoint/diagram-core-loop.webp';
import diagramGeneration from '../assets/images/pinpoint/diagram-clue-generation.webp';
import diagramRelationships from '../assets/images/pinpoint/diagram-semantic-relationships.webp';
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
            heroPinpoint, gameInitial, gameSolved, gameLight, howToPlay,
            chartDatamuse, chartDuck, chartEditorial, chartConceptNet,
            diagramLoop, diagramGeneration, diagramRelationships
        };
    },
    data() {
        return {
            links: [
                { href: 'https://pinpoint-gg.netlify.app/', label: 'Play Inkling', icon: 'play', primary: true }
            ],
            challenges: [
                { title: 'Make incomplete information actionable', text: 'One clue isn’t much to go on. Players need enough direction to make a real first guess, not a random one.' },
                { title: 'Make incorrect guesses productive', text: 'A wrong guess should teach the player something, not just cost an attempt.' },
                { title: 'Keep every puzzle approachable', text: 'Hundreds of daily puzzles need to feel consistently fair, whichever day you play.' }
            ],
            // TODO(Kyle): fill in `finding` with real evidence from your testing sessions.
            // A topic with a finding renders as an Observation → Friction → Decision → Outcome card;
            // topics without one stay in the "What I tested" table.
            research: [
                { topic: 'First-clue difficulty', question: 'Is the first clue enough to make a real guess?', related: 'First-clue standard in the clue rules (04)', finding: null },
                { topic: 'Recognizable associations', question: 'Do players see how a clue relates to the answer?', related: 'Recognizable concepts and one consistent meaning (04)', finding: null },
                { topic: 'Temperature feedback', question: 'Do players understand Hot to Cold without explanation?', related: 'Color, label, and dot feedback (05)', finding: null },
                { topic: 'Visible clues', question: 'Do players refer back to earlier clues?', related: 'Every unlocked clue stays visible (05)', finding: null },
                { topic: 'Guessing behavior', question: 'Do players build on their earlier guesses?', related: 'Guess history sorted by temperature (05)', finding: null },
                { topic: 'Difficulty and frustration', question: 'Where do puzzles feel unfair?', related: 'Editorial review (04) and gameplay analytics (07)', finding: null }
            ],
            clueRules: [
                { before: 'Too vague to guide a guess', after: 'Distinctive enough to act on, especially the first clue' },
                { before: 'Related, but unfamiliar', after: 'Recognizable, everyday concepts' },
                { before: 'From another meaning of the word', after: 'One consistent meaning of the answer' },
                { before: 'Redundant with other clues', after: 'Six clues that each add something new' },
                { before: 'Unnatural or wordy', after: 'Natural phrasing, 30 characters max' },
                { before: 'Gives the answer away', after: 'No answer leakage' },
                { before: 'Uneven difficulty', after: 'Each clue more useful than the last' }
            ],
            // Marker positions are percentages of the start-state screenshot
            annotations: [
                { n: 1, x: 10, y: 35, text: 'Unlocked clues stay in view for the whole puzzle.' },
                { n: 2, x: 54.5, y: 35, text: 'Locked clues keep their size and a familiar lock icon, so the grid never shifts.' },
                { n: 3, x: 40.5, y: 67.5, text: 'Attempt dots show how many guesses remain.' }
            ],
            temperatures: TEMPERATURES,
            guessLists: [
                { label: 'Chronological', chosen: false, guesses: GUESSES },
                { label: 'Sorted by temperature (Inkling)', chosen: true, guesses: [...GUESSES].sort((a, b) => b.level.dots - a.level.dots) }
            ],
            logoNodes: [
                { label: '1', x: 120, y: 22, labelOffset: -12 },
                { label: '2', x: 196, y: 58, labelOffset: -12 },
                { label: '3', x: 178, y: 158, labelOffset: 22 },
                { label: '4', x: 120, y: 176, labelOffset: 22 },
                { label: '5', x: 52, y: 142, labelOffset: 22 },
                { label: '6', x: 70, y: 62, labelOffset: -12 }
            ],
            improvementLoop: ['Observe', 'Identify friction', 'Investigate', 'Refine', 'Measure'],
            signals: [
                'Puzzles with disproportionately Cold guesses',
                'Clues that pull players toward unrelated ideas',
                'The same wrong guesses, again and again',
                'Inconsistent difficulty between puzzles',
                'Feedback that doesn’t match intuition'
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
            lessons: [
                { title: 'Content is part of the experience', text: 'The clues are the interface. Their quality, more than any layout decision, decided whether a puzzle felt fair.' },
                { title: 'Valid isn’t the same as intuitive', text: 'A clue can be technically correct and still fail the person reading it. Data finds candidates; judgment and testing pick the good ones.' },
                { title: 'Design continues after launch', text: 'Testing, observation, and iteration are how Inkling keeps getting better, one puzzle at a time.' }
            ]
        }
    },
    computed: {
        documentedFindings() {
            return this.research.filter(item => item.finding);
        },
        openTopics() {
            return this.research.filter(item => !item.finding);
        }
    },
    methods: {
        worthInvestigating(row) {
            return row.values[3] >= 40;
        },
        distributionLabel(row) {
            const parts = this.temperatures.map((level, i) => `${row.values[i]}% ${level.name}`).join(', ');
            return `${row.puzzle}: ${parts}${this.worthInvestigating(row) ? '. Flagged to investigate.' : ''}`;
        }
    },
    components: { CaseStudyLayout, Section, Overview, ProjectLinks }
}
</script>

<style lang="less" scoped>
/* Ordered lists here draw their own numbers */
ol {
    list-style: none;
}

/* ---------- Section rhythm ---------- */
.pp-section {
    display: flex;
    flex-direction: column;
    gap: var(--space-5);
    padding-top: var(--space-7);
    border-top: 1px solid var(--color-border);

    > p {
        max-width: 720px;
        margin: 0;
    }
}

.pp-section-first {
    gap: var(--space-2);
    padding-top: 0;
    border-top: none;
}

.pp-head {
    max-width: 760px;

    .primary-heading {
        margin-bottom: var(--space-3);
    }

    .lead {
        margin: 0;
    }
}

.pp-title {
    font-family: var(--font-heading);
    font-size: var(--text-lg);
    font-weight: var(--fw-semibold);
    line-height: 1.3;
    color: var(--color-heading);
    margin: 0 0 var(--space-2);
}

strong {
    color: var(--color-heading);
    font-weight: var(--fw-semibold);
}

.pp-label-muted {
    color: var(--color-text-muted);
}

.pp-label-good {
    color: #a78bfa;
}

.pp-note {
    font-size: var(--text-sm);
    color: var(--color-text-muted);
}

/* ---------- Figures ---------- */
.pp-figure {
    margin: 0;

    img {
        display: block;
        width: 100%;
        height: auto;
        border-radius: var(--radius);
        cursor: zoom-in;
    }
}

.pp-figure-feature {
    margin-top: var(--space-3);
}

.pp-figure-medium {
    width: min(100%, 820px);
    align-self: center;
}

.pp-caption {
    margin: var(--space-3) 0 0;
    font-size: var(--text-sm);
    line-height: 1.55;
    color: var(--color-text-muted);
}

/* Investigating / Found / Decision captions under the key charts */
.pp-insight {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: var(--space-5);
    margin-top: var(--space-4);

    p {
        margin: 0;
        font-size: var(--text-sm);
        line-height: 1.55;
    }
}

.pp-two-up {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-5);
    align-items: start;
}

/* Text beside a visual */
.pp-split {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 1.25fr);
    gap: var(--space-6);
    align-items: center;
    margin-top: var(--space-3);
}

.pp-split-text p {
    margin: 0 0 var(--space-3);
}

.pp-stack {
    display: flex;
    flex-direction: column;
    gap: var(--space-3);
    margin-top: var(--space-3);

    > p {
        max-width: 720px;
        margin: 0;
    }
}

/* ---------- 02 challenges + loops ---------- */
.pp-challenges {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: var(--space-6);

    p {
        margin: 0;
    }
}

.pp-challenge-number {
    display: block;
    margin-bottom: var(--space-2);
    font-family: var(--font-heading);
    font-size: var(--text-2xl);
    font-weight: var(--fw-bold);
    line-height: 1;
    color: var(--color-accent);
}

.pp-loop {
    display: grid;
    grid-template-columns: repeat(6, minmax(0, 1fr));
    gap: var(--space-4);

    li {
        position: relative;
        display: flex;
        flex-direction: column;
        gap: var(--space-2);
        padding: var(--space-4);
        border-radius: var(--radius);
        background-color: var(--color-surface);
        font-size: var(--text-sm);
        line-height: 1.4;
        color: var(--color-text);

        /* Connector to the next step */
        &:not(:last-child)::after {
            content: '';
            position: absolute;
            top: 50%;
            right: calc(-1 * var(--space-4));
            width: var(--space-4);
            height: 2px;
            background-color: var(--color-accent);
            opacity: 0.5;
        }
    }
}

.pp-loop-five {
    grid-template-columns: repeat(5, minmax(0, 1fr));

    li {
        align-items: center;
        flex-direction: row;
        font-family: var(--font-heading);
        font-weight: var(--fw-semibold);
        color: var(--color-heading);
    }
}

.pp-loop-number {
    display: grid;
    place-items: center;
    flex: none;
    width: 26px;
    height: 26px;
    border-radius: 50%;
    background-color: var(--color-accent);
    color: var(--color-ink);
    font-family: var(--font-heading);
    font-size: var(--text-xs);
    font-weight: var(--fw-bold);
}

/* ---------- Tables ---------- */
.pp-table {
    width: 100%;
    border-collapse: collapse;
    font-size: var(--text-sm);

    th {
        padding: 0 var(--space-4) var(--space-3) 0;
        border-bottom: 1px solid var(--color-border);
        font-family: var(--font-heading);
        font-size: var(--text-xs);
        font-weight: var(--fw-semibold);
        letter-spacing: 0.08em;
        text-transform: uppercase;
        text-align: left;
        color: var(--color-accent);
    }

    td {
        width: 50%;
        padding: var(--space-3) var(--space-4) var(--space-3) 0;
        border-bottom: 1px solid var(--color-border);
        vertical-align: top;
        color: var(--color-text);
        line-height: 1.5;
    }
}

/* ---------- 03 findings ---------- */
.pp-findings {
    display: flex;
    flex-direction: column;
    gap: var(--space-5);
}

.pp-finding-steps {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: var(--space-4);

    li {
        padding-top: var(--space-3);
        border-top: 2px solid var(--color-accent);
        font-size: var(--text-sm);
        color: var(--color-text);
    }
}

/* ---------- 04 clue example ---------- */
.pp-example {
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: end;
    gap: var(--space-4);
    max-width: 720px;
}

.pp-example-arrow {
    margin-bottom: var(--space-4);
    color: var(--color-text-muted);
}

.pp-example-caption {
    grid-column: 1 / -1;
    margin-top: 0;
}

.pp-clue {
    margin: var(--space-1) 0 0;
    padding: var(--space-3) var(--space-4);
    border-radius: 20px;
    background-color: #8b5cf6;
    color: #000;
    font-family: var(--font-nav);
    font-size: var(--text-base);
    font-weight: 500;
    text-align: center;
}

.pp-clue-weak {
    background-color: #2a2a2a;
    color: #d4d4d4;
}

/* ---------- 05 annotated screenshot ---------- */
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
    width: 22px;
    height: 22px;
    font-size: 0.75rem;
    transform: none;
}

.pp-legend-list {
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
    margin-top: var(--space-4);

    li {
        display: flex;
        align-items: flex-start;
        gap: var(--space-3);
        font-size: var(--text-sm);
        color: var(--color-text);
    }
}

/* ---------- Product recreations (fixed dark look, like the game) ---------- */
.pp-product {
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
    padding: var(--space-4);
    border: 1px solid #2e2e2e;
    border-radius: 18px;
    background-color: #1f1f1f;
    font-family: var(--font-nav);
}

.pp-temp-row {
    display: grid;
    grid-template-columns: 76px 76px 1fr;
    align-items: center;
    gap: var(--space-3);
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

/* ---------- 06 logo ---------- */
.pp-logo {
    padding: var(--space-4);
    border-radius: var(--radius);
    background-color: var(--color-surface);
    text-align: center;

    svg {
        width: 100%;
        max-width: 260px;
        height: auto;
    }
}

.pp-logo-line {
    stroke: var(--color-text-muted);
    stroke-width: 2;
}

.pp-logo-node {
    fill: var(--color-heading);
}

.pp-logo-center {
    fill: #8b5cf6;
}

.pp-logo-label {
    fill: var(--color-text-muted);
    font-family: var(--font-heading);
    font-size: 11px;
}

.pp-logo-label-center {
    fill: #a78bfa;
    font-weight: 600;
}

/* ---------- 07 analytics ---------- */
.pp-list {
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
    padding-left: var(--space-5);
    list-style: disc;
    color: var(--color-text);

    li::marker {
        color: var(--color-accent);
    }
}

.pp-status {
    display: inline-flex;
    padding: 2px 10px;
    border: 1px solid var(--color-border);
    border-radius: 999px;
    font-size: var(--text-xs);
    font-weight: var(--fw-semibold);
    color: var(--color-text-muted);
}

.pp-status-live {
    border-color: rgba(139, 92, 246, 0.45);
    color: #a78bfa;
}

.pp-chart {
    display: flex;
    flex-direction: column;
    gap: var(--space-3);
    padding: var(--space-6);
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

    .pp-title {
        margin: 0;
    }
}

.pp-chart-legend {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-4);
    margin-bottom: var(--space-2);
    font-size: var(--text-sm);
    color: var(--color-text);

    li {
        display: inline-flex;
        align-items: center;
        gap: var(--space-2);
    }
}

.pp-swatch {
    width: 12px;
    height: 12px;
    border-radius: 3px;
}

.pp-chart-row {
    display: grid;
    grid-template-columns: 80px 1fr 96px;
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
    height: 26px;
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
    font-size: var(--text-xs);
    font-weight: var(--fw-semibold);
    color: #fbbf24;
    visibility: hidden;

    &.visible {
        visibility: visible;
    }
}

/* ---------- 08 reflection ---------- */
.pp-lessons {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: var(--space-6);

    li {
        padding-top: var(--space-4);
        border-top: 2px solid var(--color-accent);
    }

    p {
        margin: 0;
    }
}

.pp-cta {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-4);
    margin-top: var(--space-4);
    padding: var(--space-5) var(--space-6);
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

        li:nth-child(3n)::after {
            display: none;
        }
    }

    .pp-loop-five {
        grid-template-columns: repeat(5, minmax(0, 1fr));

        li {
            flex-direction: column;
            align-items: flex-start;
        }

        li:nth-child(3n)::after {
            display: block;
        }
    }

    .pp-finding-steps {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (max-width: 800px) {
    .pp-two-up,
    .pp-split,
    .pp-challenges,
    .pp-insight,
    .pp-lessons,
    .pp-finding-steps {
        grid-template-columns: 1fr;
    }

    .pp-split,
    .pp-challenges,
    .pp-lessons {
        gap: var(--space-5);
    }

    .pp-insight {
        gap: var(--space-3);
    }

    .pp-loop,
    .pp-loop-five {
        grid-template-columns: 1fr;
        gap: var(--space-3);

        li {
            flex-direction: row;
            align-items: center;
        }

        /* Vertical connector on stacked steps */
        li:not(:last-child)::after,
        li:nth-child(3n):not(:last-child)::after {
            display: block;
            top: auto;
            right: auto;
            bottom: calc(-1 * var(--space-3));
            left: calc(var(--space-4) + 12px);
            width: 2px;
            height: var(--space-3);
        }
    }

    .pp-example {
        grid-template-columns: 1fr;
        align-items: stretch;
    }

    .pp-example-arrow {
        justify-self: center;
        margin: 0;
        transform: rotate(90deg);
    }

    .pp-temp-row {
        grid-template-columns: 64px 64px 1fr;
    }

    .pp-chart {
        padding: var(--space-4);
    }

    .pp-chart-row {
        grid-template-columns: 64px 1fr;
    }

    .pp-chart-flag {
        grid-column: 2;
        margin-top: calc(-1 * var(--space-2));

        &:not(.visible) {
            display: none;
        }
    }

    .pp-marker {
        width: 20px;
        height: 20px;
        font-size: 0.6875rem;
    }

    .pp-table td,
    .pp-table th {
        padding-right: var(--space-3);
    }
}
</style>
