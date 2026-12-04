<template>
    <!-- Small numbered label above a large heading, matching the Pinpoint case study.
         id + data-section let CaseStudyLayout list this heading in its section navigation. -->
    <header class="sectionBlock" :id="sectionId" :data-section="navLabel || label || title">
        <span v-if="label" class="label">{{ number ? number + ' — ' : '' }}{{ label }}</span>
        <h2 class="primary-heading">{{ title }}</h2>
        <p v-if="lead" class="lead">{{ lead }}</p>
    </header>
</template>

<script>
export default {
    props: {
        // Large heading, ideally one line: the insight of the section
        title: {
            type: String,
            required: true
        },
        // Small label above the heading, e.g. "User research"; also the section nav label
        label: {
            type: String
        },
        // Section number shown before the label, e.g. "02"
        number: {
            type: String
        },
        // Optional larger paragraph under the heading
        lead: {
            type: String
        },
        // Optional shorter label for the section navigation
        navLabel: {
            type: String
        }
    },
    computed: {
        sectionId() {
            return (this.label || this.title).toLowerCase().replace(/&/g, 'and').replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
        }
    }
}
</script>

<style>
.sectionBlock {
    margin: 0;
    padding-top: var(--space-7);
    border-top: 1px solid var(--color-border);
}

/* The rule spans the full content width; the text stays at a readable width */
.sectionBlock > * {
    max-width: 760px;
}

.sectionBlock .primary-heading {
    margin-bottom: 0;
}

.sectionBlock .lead {
    margin: var(--space-3) 0 0;
}
</style>
