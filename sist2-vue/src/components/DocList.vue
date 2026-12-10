<template>
    <div class="sist2-rows">
        <ConceptDocRow v-for="doc in docs" :key="sid(doc)" :doc="doc"
                       :selected="selected !== null && sid(selected) === sid(doc)"
                       @select="$emit('select', $event)"></ConceptDocRow>
    </div>
</template>

<script>
import {sid} from "@/util";
import ConceptDocRow from "@/components/ConceptDocRow.vue";
import Vue from "vue";

export default Vue.extend({
    name: "DocList",
    components: {ConceptDocRow},
    props: ["docs", "append", "selected"],
    mounted() {
        window.addEventListener("scroll", () => {
            const threshold = 400;
            const app = document.getElementById("app");

            if ((window.innerHeight + window.scrollY) >= app.offsetHeight - threshold) {
                this.append();
            }
        });
    },
    methods: {
        sid: sid
    }
});
</script>
