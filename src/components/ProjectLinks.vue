<template>
    <div class="project-links">
        <a v-for="link in links" :key="link.href" :href="link.href" target="_blank" rel="noopener noreferrer"
            class="button" :class="link.primary ? 'button-primary' : 'button-secondary'">
            <fa v-if="link.iconFab" :icon="['fab', link.iconFab]"></fa>
            <fa v-else-if="link.icon" :icon="link.icon"></fa>
            <span>{{ link.label }}</span>
            <span class="visually-hidden">(opens in a new tab)</span>
        </a>
    </div>
</template>

<script>
// External project links shown at the top of a case study, styled like the site's buttons.
// links: [{ href, label, icon?, iconFab?, primary? }]
export default {
    props: {
        links: {
            type: Array,
            required: true
        }
    }
}
</script>

<style scoped>
.project-links {
    display: flex;
    flex-wrap: wrap;
    gap: var(--space-3);
    margin-top: var(--space-5);
}

.project-links .button {
    text-decoration: none;
}

@media (max-width: 480px) {
    .project-links .button {
        width: 100%;
        justify-content: center;
    }
}
</style>
