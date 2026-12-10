<template>
    <svg :viewBox="'0 0 24 24'" fill="none" stroke="currentColor" stroke-width="1.8"
         stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false">
        <path v-for="(d, i) in paths" :key="i" :d="d"></path>
    </svg>
</template>

<script>
/**
 * Inline replacements for the icon set the concept page loaded from a CDN. They are stroked
 * paths on a 24x24 grid, so they inherit currentColor and need no font or sprite.
 */
const ICONS = {
    search: ["M11 19a8 8 0 1 0 0-16 8 8 0 0 0 0 16Z", "M21 21l-4.35-4.35"],
    brand: [
        "M4 8V6a2 2 0 0 1 2-2h2", "M16 4h2a2 2 0 0 1 2 2v2",
        "M20 16v2a2 2 0 0 1-2 2h-2", "M8 20H6a2 2 0 0 1-2-2v-2",
        "M13 13a3 3 0 1 0 0-6 3 3 0 0 0 0 6Z", "M15.5 15.5 19 19"
    ],
    stats: ["M12 20V10", "M18 20V4", "M6 20v-4"],
    settings: ["M4 6h10", "M18 6h2", "M4 12h4", "M12 12h8", "M4 18h12", "M20 18h0",
        "M16 4v4", "M12 10v4", "M16 16v4"],
    layers: ["M12 2 2 7l10 5 10-5-10-5Z", "M2 17l10 5 10-5", "M2 12l10 5 10-5"],
    file: ["M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8Z", "M14 2v6h6"],
    calendar: ["M3 6a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2Z",
        "M8 2v4", "M16 2v4", "M3 10h18"],
    list: ["M8 6h13", "M8 12h13", "M8 18h13", "M3 6h.01", "M3 12h.01", "M3 18h.01"],
    grid: ["M3 3h7v7H3Z", "M14 3h7v7h-7Z", "M14 14h7v7h-7Z", "M3 14h7v7H3Z"],
    external: ["M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6",
        "M15 3h6v6", "M10 14 21 3"],
    chevron: ["m9 18 6-6-6-6"],
    close: ["M18 6 6 18", "M6 6l12 12"],
    closer: ["M14.5 4h-5L7 7H4a1 1 0 0 0-1 1v11a1 1 0 0 0 1 1h16a1 1 0 0 0 1-1V8a1 1 0 0 0-1-1h-3Z"],
};

export default {
    name: "ConceptIcon",
    props: {
        name: {
            type: String,
            required: true
        }
    },
    computed: {
        paths() {
            return ICONS[this.name] || ICONS.file;
        }
    }
}
</script>

<style scoped>
svg {
    display: inline-block;
    vertical-align: middle;
}
</style>
