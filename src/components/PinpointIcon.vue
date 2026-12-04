<!-- The Pinpoint logo: six clue points joined to a central answer.
     Copied from the Pinpoint game (fingerprint/public/favicon.svg), the heavier-line version
     drawn to stay legible at icon size. Uses currentColor, so it takes the text colour.
     Decorative: always aria-hidden. -->
<template>
    <svg class="pinpoint-icon" aria-hidden="true" focusable="false" viewBox="0 0 64 64" fill="currentColor">
        <path d="M32 32L12 15M32 32L32 13M32 32L56 20M32 32L46 48M32 32L15 55M32 32L14 34"
            fill="none" stroke="currentColor" stroke-width="3.5" stroke-linecap="round" />
        <circle cx="12" cy="15" r="5.5" />
        <circle cx="32" cy="13" r="4" />
        <circle cx="56" cy="20" r="5" />
        <circle cx="46" cy="48" r="5.8" />
        <circle cx="15" cy="55" r="4.4" />
        <circle cx="14" cy="34" r="3.8" />
        <circle cx="32" cy="32" r="8" />
    </svg>
</template>

<style scoped>
.pinpoint-icon {
    flex-shrink: 0;
    width: 1.5em;
    height: 1.5em;
}
</style>
