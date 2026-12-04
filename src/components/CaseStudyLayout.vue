<template>
    <div class="cs-layout" :class="{ 'has-nav': sections.length > 1 }">
        <nav v-if="$route.meta.breadcrumb" class="cs-breadcrumb" aria-label="Breadcrumb">
            <ol>
                <li><router-link to="/">Home</router-link></li>
                <li><router-link to="/projects">Projects</router-link></li>
                <li aria-current="page">{{ $route.meta.breadcrumb }}</li>
            </ol>
        </nav>
        <!-- Rail: a full-height column in the left page margin that the nav sticks inside -->
        <div v-if="sections.length > 1" class="cs-nav-rail">
            <nav ref="nav" class="cs-nav" aria-label="Sections on this page">
                <p class="cs-nav-title">On this page</p>
                <ol>
                    <li v-for="section in sections" :key="section.id">
                        <a :href="'#' + section.id" :class="{ active: section.id === activeId }"
                            :aria-current="section.id === activeId ? 'location' : null"
                            @click.prevent="goTo(section)">{{ section.label }}</a>
                    </li>
                </ol>
            </nav>
        </div>
        <div ref="content" class="cs-content">
            <slot />
        </div>
    </div>
</template>

<script>
// Wraps a case study and builds a sticky section nav from every element in it with a
// data-section="Label" attribute (SectionBreak adds one automatically). Sections nested
// inside another section are skipped. The nav highlights the section being read.
function slugify(text) {
    return text.toLowerCase().replace(/&/g, 'and').replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
}

export default {
    data() {
        return {
            sections: [],
            activeId: null
        }
    },
    mounted() {
        this.collectSections();
        window.addEventListener('scroll', this.onScroll, { passive: true });
        window.addEventListener('resize', this.onScroll, { passive: true });
    },
    beforeUnmount() {
        window.removeEventListener('scroll', this.onScroll);
        window.removeEventListener('resize', this.onScroll);
        cancelAnimationFrame(this.frame);
    },
    methods: {
        collectSections() {
            const content = this.$refs.content;
            const used = new Set();
            this.sections = [...content.querySelectorAll('[data-section]')]
                .filter((el) => {
                    const parentSection = el.parentElement.closest('[data-section]');
                    return !parentSection || !content.contains(parentSection);
                })
                .map((el) => {
                    const label = el.dataset.section;
                    let id = el.id || slugify(label);
                    while (used.has(id)) id += '-2';
                    used.add(id);
                    el.id = id;
                    return { id, label, el };
                });
            this.$nextTick(this.updateActive);
        },
        onScroll() {
            cancelAnimationFrame(this.frame);
            this.frame = requestAnimationFrame(this.updateActive);
        },
        // Active = the last section whose top has scrolled past the sticky header area
        updateActive() {
            if (!this.sections.length) return;
            const offset = parseFloat(getComputedStyle(this.sections[0].el).scrollMarginTop) || 0;
            const threshold = offset + 48;
            let active = this.sections[0];
            for (const section of this.sections) {
                if (section.el.getBoundingClientRect().top <= threshold) active = section;
            }
            // At the very bottom, the last section is the one being read
            const atBottom = window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 4;
            if (atBottom) active = this.sections[this.sections.length - 1];

            if (active.id !== this.activeId) {
                this.activeId = active.id;
                this.$nextTick(this.revealActiveLink);
            }
        },
        // In the horizontal (mobile) bar, keep the active link scrolled into view
        revealActiveLink() {
            const nav = this.$refs.nav;
            const link = nav?.querySelector('a.active');
            if (!nav || !link || nav.scrollWidth <= nav.clientWidth) return;
            const left = link.offsetLeft - (nav.clientWidth - link.offsetWidth) / 2;
            nav.scrollTo({ left, behavior: 'smooth' });
        },
        goTo(section) {
            const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
            section.el.scrollIntoView({ behavior: reduceMotion ? 'auto' : 'smooth', block: 'start' });
            history.replaceState(history.state, '', '#' + section.id);
            this.activeId = section.id;
        }
    }
}
</script>

<style>
/* Not scoped: applies to the section targets inside each case study */
.cs-layout [data-section] {
    scroll-margin-top: calc(var(--nav-height) + var(--space-5));
}

/* Below 1560px there's no room in the margin, so the horizontal bar is used */
@media (max-width: 1559px) {
    .cs-layout.has-nav [data-section] {
        /* sticky header + the horizontal section bar */
        scroll-margin-top: calc(var(--nav-height) + 56px + var(--space-4));
    }
}

@media (max-width: 800px) {
    .cs-layout.has-nav [data-section] {
        scroll-margin-top: calc(var(--nav-height-mobile) + 56px + var(--space-4));
    }
}
</style>

<style scoped>
/* ---------- Breadcrumbs ---------- */
.cs-breadcrumb {
    margin-bottom: var(--space-5);
    font-family: var(--font-nav);
    font-size: 0.875rem;
}

.cs-breadcrumb ol {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    list-style: none;
}

.cs-breadcrumb li {
    display: flex;
    align-items: center;
    color: var(--color-heading);
}

/* Chevron separator between items */
.cs-breadcrumb li + li::before {
    content: "";
    width: 6px;
    height: 6px;
    margin: 0 var(--space-3);
    border-top: 1.5px solid var(--color-text-muted);
    border-right: 1.5px solid var(--color-text-muted);
    transform: rotate(45deg);
}

.cs-breadcrumb a {
    color: var(--color-text-muted);
    text-decoration: none;
    transition: color 0.2s ease;
}

.cs-breadcrumb a:hover {
    color: var(--color-heading);
}

.cs-breadcrumb a:focus-visible {
    outline: 2px solid var(--color-accent);
    outline-offset: 2px;
    border-radius: 2px;
}

/* Content keeps the full container width; the nav floats in the left page margin */
.cs-layout {
    position: relative;
}

/* ---------- Wide screens: sticky nav in the left margin ---------- */
.cs-nav-rail {
    position: absolute;
    top: 0;
    bottom: 0;
    right: calc(100% + var(--space-6));
    width: 172px;
}

.cs-nav {
    position: sticky;
    top: calc(var(--nav-height) + var(--space-5));
    max-height: calc(100vh - var(--nav-height) - var(--space-7));
    overflow-y: auto;
    padding-top: var(--space-2);
    font-family: var(--font-nav);
}

.cs-nav-title {
    margin: 0 0 var(--space-3);
    font-size: 0.75rem;
    font-weight: var(--fw-semibold);
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--color-text-muted);
}

.cs-nav ol {
    display: flex;
    flex-direction: column;
    list-style: none;
    border-left: 1px solid var(--color-border);
}

.cs-nav a {
    display: block;
    margin-left: -1px;
    padding: var(--space-2) var(--space-3);
    border-left: 2px solid transparent;
    font-size: 0.875rem;
    line-height: 1.35;
    color: var(--color-text-muted);
    transition: color 0.2s ease, border-color 0.2s ease;
}

.cs-nav a:hover {
    color: var(--color-heading);
}

.cs-nav a.active {
    border-left-color: var(--color-accent);
    color: var(--color-heading);
    font-weight: var(--fw-semibold);
}

/* ---------- Narrower screens: sticky horizontal bar above the content ---------- */
@media (max-width: 1559px) {
    /* The rail steps aside so the nav can stick for the whole page */
    .cs-nav-rail {
        display: contents;
    }

    .cs-nav {
        position: sticky;
        top: var(--nav-height);
        z-index: 8000; /* below the site header (9000) */
        display: flex;
        align-items: center;
        max-height: none;
        margin: 0 calc(-1 * var(--gutter)) var(--space-5);
        padding: var(--space-2) var(--gutter);
        overflow-x: auto;
        overflow-y: hidden;
        /* Panel colour + bottom border painted out to the screen edges, like the site header.
           border-image outset is drawn outside the box without widening the page. */
        border-image: linear-gradient(to top, var(--nav-border) 1px, var(--nav-panel-bg) 1px) fill 0 / 0 / 0 100vmax;
        scrollbar-width: none;
    }

    .cs-nav::-webkit-scrollbar {
        display: none;
    }

    .cs-nav-title {
        display: none;
    }

    .cs-nav ol {
        flex-direction: row;
        gap: var(--space-1);
        border-left: none;
    }

    .cs-nav a {
        margin-left: 0;
        padding: var(--space-2) var(--space-3);
        border-left: none;
        border-radius: 999px;
        white-space: nowrap;
    }

    .cs-nav a.active {
        background-color: var(--nav-active-bg);
    }
}

@media (max-width: 800px) {
    .cs-nav {
        top: var(--nav-height-mobile);
    }
}

@media (prefers-reduced-motion: reduce) {
    .cs-nav a {
        transition: none;
    }
}
</style>
