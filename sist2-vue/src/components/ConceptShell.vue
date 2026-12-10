<template>
    <div class="sist2-app">
        <aside class="sist2-side" aria-label="Main navigation">
            <router-link class="sist2-brand" to="/" exact>
                <span class="sist2-brandmark"><ConceptIcon name="brand"></ConceptIcon></span>
                <span class="sist2-word">sist2</span>
                <small v-if="info">v{{ info.version }}</small>
            </router-link>

            <div class="sist2-side-label">{{ $t("concept.workspace") }}</div>
            <router-link class="sist2-navitem" to="/" exact>
                <ConceptIcon name="search"></ConceptIcon>
                <span>{{ $t("concept.search") }}</span>
            </router-link>
            <router-link class="sist2-navitem" to="/stats">
                <ConceptIcon name="stats"></ConceptIcon>
                <span>{{ $t("stats") }}</span>
            </router-link>
            <router-link class="sist2-navitem" to="/config">
                <ConceptIcon name="settings"></ConceptIcon>
                <span>{{ $t("config") }}</span>
            </router-link>

            <div class="sist2-side-space"></div>
            <div class="sist2-side-label">{{ $t("concept.yourIndexes") }}</div>
            <button class="sist2-navitem" :class="{active: selectedIndices.length === 0}"
                    type="button" @click="selectAll()">
                <ConceptIcon name="layers"></ConceptIcon>
                <span>{{ $t("concept.allIndexes") }}</span>
            </button>
            <button v-for="idx in indices" :key="idx.id" class="sist2-navitem"
                    :class="{active: isSelected(idx)}" type="button" @click="toggleIndex(idx)">
                <span class="sist2-dot" :class="{gray: !isSelected(idx)}"></span>
                <span>{{ idx.name }}</span>
            </button>

            <div class="sist2-side-bottom">
                <div class="sist2-avatar">{{ initial }}</div>
                <div>
                    <strong :title="info && info.tagline ? info.tagline : ''">{{ $t("concept.localInstance") }}</strong>
                    <span>{{ backendLabel }}</span>
                </div>
            </div>
        </aside>

        <main class="sist2-workspace">
            <header class="sist2-topbar">
                <span>{{ $t("concept.workspace") }}</span>
                <ConceptIcon name="chevron"></ConceptIcon>
                <span class="sist2-crumb">{{ crumb }}</span>
                <div class="sist2-topright">
                    <span class="sist2-live">
                        <span class="sist2-dot"></span>
                        {{ $t("concept.indexesLoaded") }}
                    </span>
                    <button class="sist2-badge" type="button" :title="$t('concept.theme')" @click="toggleTheme()">
                        {{ optTheme === "black" ? "dark" : "light" }}
                    </button>
                    <button v-if="$auth && $auth.isAuthenticated" class="sist2-badge" type="button"
                            @click="$auth.logout()">{{ $t("concept.logout") }}
                    </button>
                </div>
            </header>

            <div class="sist2-content">
                <slot></slot>
            </div>
        </main>
    </div>
</template>

<script>
import ConceptIcon from "@/components/ConceptIcon.vue";
import {mapGetters, mapMutations} from "vuex";

export default {
    name: "ConceptShell",
    components: {ConceptIcon},
    computed: {
        ...mapGetters(["indices", "sist2Info", "selectedIndices", "optTheme"]),
        info() {
            return this.sist2Info;
        },
        crumb() {
            const route = this.$route;
            if (route.name === "Stats") {
                return this.$t("stats");
            }
            if (route.name === "Configuration") {
                return this.$t("config");
            }
            if (route.name === "File") {
                return this.$t("concept.file");
            }
            return this.$t("concept.search");
        },
        backendLabel() {
            if (!this.info) {
                return "";
            }
            return this.info.searchBackend === "sqlite"
                ? "SQLite index"
                : "Elasticsearch " + (this.info.esVersion || "");
        },
        initial() {
            return "s";
        }
    },
    methods: {
        ...mapMutations(["setSelectedIndices", "setOptTheme"]),
        isSelected(idx) {
            return this.selectedIndices.some(selected => selected.id === idx.id);
        },
        selectAll() {
            this.setSelectedIndices([]);
        },
        toggleIndex(idx) {
            const current = this.selectedIndices;
            if (this.isSelected(idx)) {
                this.setSelectedIndices(current.filter(selected => selected.id !== idx.id));
            } else {
                this.setSelectedIndices([...current, idx]);
            }
        },
        toggleTheme() {
            this.setOptTheme(this.optTheme === "black" ? "light" : "black");
        }
    }
}
</script>
