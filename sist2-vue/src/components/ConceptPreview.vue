<template>
    <aside class="sist2-preview" aria-label="File preview">
        <div class="sist2-preview-top">
            <h2>{{ $t("concept.filePreview") }}</h2>
            <button v-if="doc" type="button" class="sist2-clear" :title="$t('concept.moreInfo')"
                    @click="showInfo = true">
                <ConceptIcon name="list"></ConceptIcon>
            </button>
        </div>

        <div v-if="!doc" class="sist2-preview-body sist2-empty">
            {{ $t("concept.noSelection") }}
        </div>

        <div v-else class="sist2-preview-body">
            <div class="sist2-stage">
                <img v-if="thumbnail" :src="thumbnail" alt="">
                <div v-else class="sist2-paper">
                    <ConceptIcon name="file"></ConceptIcon>
                </div>
            </div>

            <div class="sist2-preview-name">{{ name }}</div>
            <div class="sist2-preview-path">{{ path }}</div>

            <a class="sist2-open" :href="fileUrl" target="_blank" rel="noopener">
                <ConceptIcon name="external"></ConceptIcon>
                {{ $t("concept.openFile") }}
            </a>

            <div class="sist2-details-title">{{ $t("concept.fileDetails") }}</div>
            <div class="sist2-detail">
                <span>{{ $t("concept.fileTypeLabel") }}</span>
                <span>{{ source.mime }}</span>
            </div>
            <div class="sist2-detail">
                <span>{{ $t("concept.sizeLabel") }}</span>
                <span>{{ size }}</span>
            </div>
            <div class="sist2-detail">
                <span>{{ $t("concept.modifiedLabel") }}</span>
                <span>{{ date }}</span>
            </div>
            <div class="sist2-detail">
                <span>{{ $t("concept.indexLabel") }}</span>
                <span>{{ indexName }}</span>
            </div>

            <template v-if="tags.length > 0">
                <div class="sist2-details-title">{{ $t("tags") }}</div>
                <div>
                    <span v-for="tag in tags" :key="tag.rawText" class="sist2-tag"
                          :style="{background: tag.bg, color: tag.fg}">{{ tag.text }}</span>
                </div>
            </template>
        </div>

        <DocInfoModal v-if="doc" :show="showInfo" :doc="doc" @close="showInfo = false"></DocInfoModal>
    </aside>
</template>

<script>
import ConceptIcon from "@/components/ConceptIcon.vue";
import DocInfoModal from "@/components/DocInfoModal.vue";
import {humanDate, humanFileSize, sid} from "@/util";

export default {
    name: "ConceptPreview",
    components: {ConceptIcon, DocInfoModal},
    props: {
        doc: {
            type: Object,
            default: null
        }
    },
    data: () => ({
        showInfo: false
    }),
    computed: {
        source() {
            return this.doc._source;
        },
        id() {
            return sid(this.doc);
        },
        thumbnail() {
            if (!this.doc._props.hasThumbnail) {
                return null;
            }
            return `t/${this.id}`;
        },
        // Formats the browser cannot decode are re-encoded by /p/ (see Sist2Api.TRANSCODED_MIME_TYPES)
        fileUrl() {
            return (this.doc._props.needsTranscode ? "p/" : "f/") + this.id;
        },
        name() {
            return this.source.name + (this.source.extension ? "." + this.source.extension : "");
        },
        path() {
            return "/" + (this.source.path || "") + "/" + this.name;
        },
        size() {
            return this.source.size != null ? humanFileSize(this.source.size) : "";
        },
        date() {
            return this.source.mtime ? humanDate(this.source.mtime) : "—";
        },
        tags() {
            return this.doc._tags || [];
        },
        indexName() {
            const index = this.$store.getters.indexMap[this.source.index];
            return index ? index.name : String(this.source.index);
        }
    },
    watch: {
        // A new selection never reopens the modal of the previous document
        doc() {
            this.showInfo = false;
        }
    }
}
</script>
