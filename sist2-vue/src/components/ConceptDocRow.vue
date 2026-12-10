<template>
    <button class="sist2-row" :class="{selected: selected}" type="button" @click="$emit('select', doc)">
        <span class="sist2-file-main">
            <span class="sist2-file-icon">
                <img v-if="thumbnail" :src="thumbnail" alt="" loading="lazy">
                <template v-else>{{ extension }}</template>
            </span>
            <span style="min-width: 0">
                <span class="sist2-filename">{{ name }}</span>
                <span class="sist2-filepath">{{ path }}</span>
            </span>
        </span>

        <span class="sist2-filedate">{{ date }}</span>
        <span class="sist2-filesize">{{ size }}</span>

        <span v-if="excerpt" class="sist2-excerpt" v-html="excerpt"></span>
    </button>
</template>

<script>
import {escapeHtml, ext, humanDate, humanFileSize, sid} from "@/util";

export default {
    name: "ConceptDocRow",
    props: {
        doc: {
            type: Object,
            required: true
        },
        selected: {
            type: Boolean,
            default: false
        }
    },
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
        name() {
            return this.source.name + (this.source.extension ? "." + this.source.extension : "");
        },
        path() {
            return "/" + (this.source.path || "");
        },
        extension() {
            return ext(this.doc).replace(/^\./, "").toUpperCase();
        },
        date() {
            return this.source.mtime ? humanDate(this.source.mtime) : "—";
        },
        size() {
            return this.source.size != null ? humanFileSize(this.source.size) : "";
        },
        // The server already marks the matched terms; anything read straight out of _source is
        // escaped here, because the row renders it as HTML
        excerpt() {
            const highlight = this.doc.highlight && this.doc.highlight.content;

            if (highlight) {
                const text = Array.isArray(highlight) ? highlight[0] : highlight;
                if (text) {
                    return text;
                }
            }

            const content = this.source.content;

            if (!content) {
                return "";
            }

            const plain = escapeHtml(content.replace(/\s+/g, " ").trim());
            return plain.length > 220 ? plain.slice(0, 220) + "…" : plain;
        }
    }
}
</script>
