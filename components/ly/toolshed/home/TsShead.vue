<!-- Toolshed: a section head (the title in the display face, an optional line under it), the carousel's two round
     arrows when the section scrolls sideways, and an optional "more" pill. -->
<template>
  <div class="sh-shead">
    <div class="sh-shead-t">
      <h2>{{ title }}</h2>
      <p v-if="sub">{{ sub }}</p>
    </div>
    <div v-if="arrows" class="sh-arrows">
      <button :aria-label="t('ts.home.prev', 'Previous')" class="sh-arrow" type="button" @click="$emit('scroll', -1)"><ly-icon name="left" /></button>
      <button :aria-label="t('ts.home.next', 'Next')" class="sh-arrow" type="button" @click="$emit('scroll', 1)"><ly-icon name="right" /></button>
    </div>
    <router-link v-if="to && more" :to="to" class="sh-more">{{ more }}</router-link>
  </div>
</template>

<script>
import LyIcon from "../../LyIcon.vue";
import { t } from "../../../kalio/i18n/kalio-i18n";

export default {
  name: "TsShead",
  components: { LyIcon },
  props: {
    title: { type: String, default: "" },
    sub: { type: String, default: "" },
    more: { type: String, default: "" },
    to: { type: [Object, String], default: null },
    arrows: Boolean,
  },
  emits: ["scroll"],
  methods: { t },
};
</script>
