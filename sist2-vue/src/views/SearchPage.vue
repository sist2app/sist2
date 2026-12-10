<template>
    <div class="sist2-page">
        <Lightbox></Lightbox>
        <HelpDialog :show="showHelp" @close="showHelp = false"></HelpDialog>

        <div class="sist2-intro">
            <div>
                <div class="sist2-eyebrow">{{ $t("concept.introEyebrow") }}</div>
                <h1>{{ $t("concept.introTitle") }}</h1>
                <p>{{ $t("concept.introSubtitle") }}</p>
            </div>
            <div class="sist2-shortcut">
                {{ $t("concept.quickSearch") }} <span class="sist2-kbd">/</span>
            </div>
        </div>

        <form class="sist2-searchbox" @submit.prevent="search(true)">
            <ConceptIcon name="search"></ConceptIcon>
            <input ref="searchInput" :value="searchText" autocomplete="off"
                   :placeholder="$t('concept.searchPlaceholder')"
                   @input="setSearchText($event.target.value)">
            <label v-if="fuzzyAvailable" class="sist2-check">
                <input type="checkbox" :checked="fuzzy" @change="setFuzzy($event.target.checked)">
                {{ $t("searchBar.fuzzy") }}
            </label>
            <button type="button" class="sist2-clear" @click="showHelp = true">{{ $t("help.help") }}</button>
            <button type="submit" class="sist2-searchbutton">{{ $t("concept.searchButton") }}</button>
        </form>

        <EmbeddingsSearchBar v-if="hasEmbeddings" class="mt-3"></EmbeddingsSearchBar>

        <div class="sist2-filters">
            <span class="sist2-filter-label">{{ $t("concept.filterBy") }}</span>

            <label class="sist2-filter">
                <ConceptIcon name="layers"></ConceptIcon>
                <select :value="indexFilterValue" @change="onIndexFilter($event.target.value)">
                    <option value="all">{{ $t("concept.allIndexes") }}</option>
                    <option v-for="idx in indices" :key="idx.id" :value="String(idx.id)">
                        {{ idx.name }}
                    </option>
                </select>
            </label>

            <label class="sist2-filter">
                <ConceptIcon name="file"></ConceptIcon>
                <select :value="mimeFilterValue" @change="onMimeFilter($event.target.value)">
                    <option value="all">{{ $t("concept.fileType") }}</option>
                    <optgroup v-for="group in mimeGroups" :key="group.id" :label="group.id">
                        <option :value="'cat:' + group.id">{{ $t("concept.allOf", {type: group.id}) }}</option>
                        <option v-for="child in group.children" :key="child.id" :value="child.id">
                            {{ child.text }}
                        </option>
                    </optgroup>
                </select>
            </label>

            <label class="sist2-filter">
                <ConceptIcon name="calendar"></ConceptIcon>
                <select :value="datePreset" @change="onDateFilter($event.target.value)">
                    <option value="all">{{ $t("concept.anyTime") }}</option>
                    <option value="7">{{ $t("concept.lastDays", {days: 7}) }}</option>
                    <option value="30">{{ $t("concept.lastDays", {days: 30}) }}</option>
                    <option value="365">{{ $t("concept.lastDays", {days: 365}) }}</option>
                </select>
            </label>

            <button type="button" class="sist2-filter" @click="filtersOpen = !filtersOpen">
                <ConceptIcon name="settings"></ConceptIcon>
                {{ filtersOpen ? $t("concept.fewerFilters") : $t("concept.moreFilters") }}
                <span v-if="activeFilterCount > 0" class="sist2-count">{{ activeFilterCount }}</span>
            </button>

            <button type="button" class="sist2-clear" @click="clearFilters()">
                {{ $t("concept.clearFilters") }}
            </button>
        </div>

        <div v-if="filtersOpen" class="sist2-drawer">
            <b-row>
                <b-col md="6">
                    <h3>{{ $t("concept.size") }}</h3>
                    <div style="height: 60px">
                        <SizeSlider></SizeSlider>
                    </div>
                    <h3 class="mt-3">{{ $t("concept.dates") }}</h3>
                    <DateSlider></DateSlider>
                </b-col>
                <b-col md="6">
                    <h3>{{ $t("tags") }}</h3>
                    <TagPicker :show-search-bar="$store.state.optShowTagPickerFilter"></TagPicker>
                </b-col>
            </b-row>
            <b-row class="mt-2">
                <b-col md="6">
                    <h3>{{ $t("concept.paths") }}</h3>
                    <PathTree @search="search(true)"></PathTree>
                </b-col>
                <b-col md="6">
                    <h3>{{ $t("mimeTypes") }}</h3>
                    <MimePicker></MimePicker>
                </b-col>
            </b-row>
        </div>

        <b-alert v-show="!uiLoading && showLoadError" show variant="danger" class="mt-2">
            {{ $t("toast.loadErr") }}
        </b-alert>

        <div v-if="uiLoading" class="sist2-card" style="padding: 24px">
            <Preloader></Preloader>
        </div>

        <div v-else-if="!showLoadError" class="sist2-grid">
            <section class="sist2-card" aria-label="Search results">
                <div class="sist2-result-head">
                    <h2>{{ $t("concept.allFiles") }}</h2>
                    <span class="sist2-meta">{{ hitCount }} {{ hitCount === 1 ? $t("hit") : $t("hits") }}</span>
                    <div class="sist2-head-right">
                        <template v-if="hitCount !== 0">
                            <SortSelect></SortSelect>
                            <DisplayModeToggle></DisplayModeToggle>
                        </template>
                    </div>
                </div>

                <div v-if="optDisplay !== 'grid' && docs.length > 0" class="sist2-columns">
                    <span>{{ $t("concept.name") }}</span>
                    <span>{{ $t("concept.modified") }}</span>
                    <span>{{ $t("concept.size") }}</span>
                </div>

                <DocCardWall v-if="optDisplay === 'grid'" :docs="docs" :append="appendFunc"></DocCardWall>
                <DocList v-else :docs="docs" :append="appendFunc" :selected="selectedDoc"
                         @select="onSelectDoc"></DocList>

                <div v-if="docs.length === 0 && !searchBusy" class="sist2-empty">
                    {{ $t("concept.noResults") }}
                </div>

                <div v-if="searchBusy" style="padding: 18px">
                    <Preloader></Preloader>
                </div>

                <div class="sist2-result-footer">
                    <span>{{ $t("concept.showing", {shown: docs.length, total: hitCount}) }}</span>
                    <span v-if="uiReachedScrollEnd === false" class="sist2-clear">
                        {{ $t("concept.scrollForMore") }}
                    </span>
                </div>
            </section>

            <ConceptPreview :doc="selectedDoc"></ConceptPreview>
        </div>
    </div>
</template>

<script>
import {debounce as _debounce, sid} from "@/util";
import Preloader from "@/components/Preloader.vue";
import {mapActions, mapGetters, mapMutations} from "vuex";
import Vue from "vue";
import Sist2Query from "@/Sist2ElasticsearchQuery";
import DocCardWall from "@/components/DocCardWall.vue";
import Lightbox from "@/components/Lightbox.vue";
import LightboxCaption from "@/components/LightboxCaption.vue";
import MimePicker from "../components/MimePicker.vue";
import PathTree from "@/components/PathTree.vue";
import SizeSlider from "@/components/SizeSlider.vue";
import DateSlider from "@/components/DateSlider.vue";
import TagPicker from "@/components/TagPicker.vue";
import DocList from "@/components/DocList.vue";
import HelpDialog from "@/components/HelpDialog.vue";
import EmbeddingsSearchBar from "@/components/EmbeddingsSearchBar.vue";
import ConceptIcon from "@/components/ConceptIcon.vue";
import ConceptPreview from "@/components/ConceptPreview.vue";
import DisplayModeToggle from "@/components/DisplayModeToggle.vue";
import SortSelect from "@/components/SortSelect.vue";
import Sist2Api from "@/Sist2Api";


export default Vue.extend({
    components: {
        DisplayModeToggle,
        SortSelect,
        ConceptPreview,
        ConceptIcon,
        EmbeddingsSearchBar,
        HelpDialog,
        DocList,
        TagPicker,
        DateSlider,
        SizeSlider, PathTree, MimePicker, Lightbox, DocCardWall, Preloader
    },
    data: () => ({
        uiLoading: true,
        search: undefined,
        docs: [],
        docIds: new Set(),
        docChecksums: new Set(),
        searchBusy: false,
        searchQueued: false,
        Sist2Query: Sist2Query,
        showHelp: false,
        showLoadError: false,
        filtersOpen: false,
        datePreset: "all",
        selectedDoc: null,
        onKeydown: null
    }),
    computed: {
        ...mapGetters([
            "indices", "optDisplay", "searchText", "fuzzy", "fuzzyAvailable", "selectedMimeTypes",
            "selectedIndices", "selectedTags", "dateMin", "dateMax", "sizeMin", "sizeMax", "optTheme"
        ]),
        hasEmbeddings() {
            return Sist2Api.models().length > 0;
        },
        hitCount() {
            const first = this.$store.state.firstQueryResults;

            if (first == null || first.aggregations == null) {
                return 0;
            }

            return first.aggregations.total_count.value;
        },
        uiReachedScrollEnd() {
            return this.$store.state.uiReachedScrollEnd;
        },
        mimeGroups() {
            return this.$store.state.uiMimeMap || [];
        },
        indexFilterValue() {
            return this.selectedIndices.length === 1 ? String(this.selectedIndices[0].id) : "all";
        },
        mimeFilterValue() {
            const selected = this.selectedMimeTypes;

            if (selected.length === 0) {
                return "all";
            }

            const group = this.mimeGroups.find(node =>
                node.children != null && node.children.length === selected.length &&
                node.children.every(child => selected.includes(child.id)));

            return group ? "cat:" + group.id : selected[0];
        },
        activeFilterCount() {
            let count = 0;

            if (this.selectedTags.length > 0) {
                count++;
            }
            if (this.sizeMin !== undefined || this.sizeMax !== undefined) {
                count++;
            }
            if (this.$store.state.selectedPaths.length > 0) {
                count++;
            }
            if (this.datePreset !== "all" && (this.dateMin !== undefined || this.dateMax !== undefined)) {
                // already counted by its own chip
            }

            return count;
        }
    },
    mounted() {
        // Handle touch events
        window.ontouchend = () => this.$store.commit("busTouchEnd");
        window.ontouchcancel = () => this.$store.commit("busTouchEnd");

        // "/" focuses the search box the way the concept page advertises, but never while the
        // user is typing somewhere else
        this.onKeydown = (event) => {
            const tag = document.activeElement ? document.activeElement.tagName : "";
            if (event.key === "/" && !["INPUT", "TEXTAREA", "SELECT"].includes(tag)) {
                event.preventDefault();
                if (this.$refs.searchInput) {
                    this.$refs.searchInput.focus();
                }
            }
        };
        document.addEventListener("keydown", this.onKeydown);

        this.search = _debounce(async (clear) => {
            if (clear) {
                await this.clearResults();
            }

            await this.searchNow();

        }, 350);

        this.$store.dispatch("loadFromArgs", this.$route).then(() => {
            this.$store.subscribe(() => this.$store.dispatch("updateArgs", this.$router));
            this.$store.subscribe((mutation) => {
                if ([
                    "setSizeMin", "setSizeMax", "setDateMin", "setDateMax", "setSearchText", "setSelectedPaths",
                    "setSortMode", "setOptHighlight", "setOptFragmentSize", "setFuzzy", "setSize", "setSelectedIndices",
                    "setSelectedMimeTypes", "setSelectedTags", "setOptQueryMode", "setOptSearchInPath",
                    "setEmbedding"
                ].includes(mutation.type)) {
                    if (this.searchBusy) {
                        // What is typed while a search is running is what the user is waiting
                        // for; dropping it leaves the page answering a query they moved on from
                        this.searchQueued = true;
                        return;
                    }

                    this.search(true);
                }
            });
        });

        this.setIndices(this.$store.getters["sist2Info"].indices)

        Sist2Api.getDateRange().then((range) => {
            this.setDateBoundsMin(range.min);
            this.setDateBoundsMax(range.max);

            const doBlankSearch = !this.$store.state.optUpdateMimeMap;

            // Returned, so that a failure here is handled below rather than leaving the page loading
            return Sist2Api.getMimeTypes(Sist2Query.searchQuery(doBlankSearch)).then(({mimeMap}) => {
                this.$store.commit("setUiMimeMap", mimeMap);
                this.uiLoading = false;
                this.search(true);
            });
        }).catch(error => {
            console.log(error);

            // Whatever went wrong - including a request that never reached the server, which has
            // no response to read a status from - the page cannot be left on its loading screen
            this.uiLoading = false;
            this.showLoadError = true;
        });
    },
    methods: {
        ...mapActions({
            setSist2Info: "setSist2Info",
        }),
        ...mapMutations({
            setIndices: "setIndices",
            setDateBoundsMin: "setDateBoundsMin",
            setDateBoundsMax: "setDateBoundsMax",
            setTags: "setTags",
            setSearchText: "setSearchText",
            setFuzzy: "setFuzzy",
            setSelectedMimeTypes: "setSelectedMimeTypes",
            setSelectedIndices: "setSelectedIndices",
            setDateMin: "setDateMin",
            setDateMax: "setDateMax",
            setSizeMin: "setSizeMin",
            setSizeMax: "setSizeMax",
            setSelectedTags: "setSelectedTags",
            setSelectedPaths: "setSelectedPaths",
            setPathText: "setPathText"
        }),
        showErrorToast() {
            this.$bvToast.toast(
                this.$t("toast.esConnErr"),
                {
                    title: this.$t("toast.esConnErrTitle"),
                    noAutoHide: true,
                    toaster: "b-toaster-bottom-right",
                    headerClass: "toast-header-error",
                    bodyClass: "toast-body-error",
                });
        },
        showSyntaxErrorToast: function () {
            this.$bvToast.toast(
                this.$t("toast.esQueryErr"),
                {
                    title: this.$t("toast.esQueryErrTitle"),
                    noAutoHide: true,
                    toaster: "b-toaster-bottom-right",
                    headerClass: "toast-header-warning",
                    bodyClass: "toast-body-warning",
                });
        },
        async searchNow() {
            this.searchBusy = true;
            await this.$store.dispatch("incrementQuerySequence");
            this.$store.commit("busSearch");

            Sist2Api.search().then(async (resp) => {
                await this.handleSearch(resp);
                this.searchBusy = false;
                this.searchQueuedNow();
            }).catch(err => {
                console.log(err)
                // A search that fails has to release the page, or nothing is ever searched again
                this.searchBusy = false;
                this.searchQueuedNow();

                if (err.response && err.response.status === 500 && this.$store.state.optQueryMode === "advanced") {
                    this.showSyntaxErrorToast();
                } else {
                    this.showErrorToast();
                }
            });
        },
        searchQueuedNow() {
            if (!this.searchQueued) {
                return;
            }

            this.searchQueued = false;
            this.search(true);
        },
        async clearResults() {
            this.docs = [];
            this.docIds.clear();
            this.docChecksums.clear();
            this.selectedDoc = null;
            await this.$store.dispatch("clearResults");
            this.$store.commit("setUiReachedScrollEnd", false);
        },
        async handleSearch(resp) {
            if (resp.hits.hits.length === 0 || resp.hits.hits.length < this.$store.state.optSize) {
                this.$store.commit("setUiReachedScrollEnd", true);
            }

            resp.hits.hits = resp.hits.hits.filter(hit => !this.docIds.has(hit._id));

            if (this.$store.state.optHideDuplicates) {
                resp.hits.hits = resp.hits.hits.filter(hit => {

                    if (!("checksum" in hit._source)) {
                        return true;
                    }

                    // A checksum only covers the bytes the parser read, so pair it with the size
                    const key = `${hit._source.checksum}:${hit._source.size}`;
                    const isDupe = !this.docChecksums.has(key);
                    this.docChecksums.add(key);
                    return isDupe;
                });
            }

            for (const hit of resp.hits.hits) {
                if (hit._props.isPlayableImage || hit._props.isPlayableVideo) {
                    hit._seq = await this.$store.dispatch("getKeySequence");

                    let source = `f/${sid(hit)}`;
                    if (hit._props.needsTranscode) {
                        source = `p/${sid(hit)}`;
                    }

                    this.$store.commit("addLightboxSource", {
                        source: source,
                        thumbnail_count: hit._props.hasThumbnail
                            ? `t/${sid(hit)}`
                            : null,
                        caption: {
                            component: LightboxCaption,
                            props: {hit: hit}
                        },
                        type: hit._props.isVideo ? "video" : "image"
                    });
                }
            }

            await this.$store.dispatch("remountLightbox");
            this.$store.commit("setLastQueryResult", resp);
            if (this.$store.state.firstQueryResults == null) {
                this.$store.commit("setFirstQueryResult", resp);
            }

            this.docs.push(...resp.hits.hits);

            resp.hits.hits.forEach(hit => this.docIds.add(hit._id));

            // The preview pane always has something to show; it keeps following the user's
            // selection until that document is no longer part of the result set
            if (this.selectedDoc === null && this.docs.length > 0) {
                this.selectedDoc = this.docs[0];
            }
        },
        appendFunc() {
            if (!this.$store.state.uiReachedScrollEnd && this.search && !this.searchBusy) {
                this.searchNow();
            }
        },
        onSelectDoc(doc) {
            this.selectedDoc = doc;
        },
        onIndexFilter(value) {
            if (value === "all") {
                this.setSelectedIndices([]);
                return;
            }

            const index = this.indices.find(idx => String(idx.id) === value);
            this.setSelectedIndices(index ? [index] : []);
        },
        onMimeFilter(value) {
            if (value === "all") {
                this.setSelectedMimeTypes([]);
            } else if (value.startsWith("cat:")) {
                const group = this.mimeGroups.find(node => "cat:" + node.id === value);
                this.setSelectedMimeTypes(group && group.children ? group.children.map(child => child.id) : []);
            } else {
                this.setSelectedMimeTypes([value]);
            }
        },
        onDateFilter(days) {
            this.datePreset = days;

            if (days === "all") {
                this.setDateMin(undefined);
                this.setDateMax(undefined);
                return;
            }

            const now = Math.floor(Date.now() / 1000);
            this.setDateMin(now - Number(days) * 86400);
            this.setDateMax(undefined);
        },
        clearFilters() {
            this.setSearchText("");
            this.setSelectedMimeTypes([]);
            this.setSelectedIndices([]);
            this.setSelectedTags([]);
            this.setSelectedPaths([]);
            this.setPathText("");
            this.setDateMin(undefined);
            this.setDateMax(undefined);
            this.setSizeMin(undefined);
            this.setSizeMax(undefined);
            this.datePreset = "all";
        }
    },
    beforeDestroy() {
        document.removeEventListener("keydown", this.onKeydown);
    },
    beforeRouteUpdate(to, from, next) {
        if (this.$store.state.uiLightboxIsOpen) {
            this.$store.commit("_setUiShowLightbox", false);
            next(false);
        } else {
            next();
        }
    },
})
</script>

<style>

#search-panel {
    box-shadow: 0 .125rem .25rem rgba(0, 0, 0, .08) !important;
    border-radius: 0;
    border: none;
}

.toast-header-info, .toast-body-info {
    background: #2196f3;
    color: #fff !important;
}

.toast-header-error, .toast-body-error {
    background: #a94442;
    color: #f2dede !important;
}

.toast-header-error {
    color: #fff !important;
    border-bottom: none;
    margin-bottom: -1em;
}

.toast-header-error .close {
    text-shadow: none;
}

.toast-header-warning, .toast-body-warning {
    background: #FF8F00;
    color: #FFF3E0 !important;
}
</style>