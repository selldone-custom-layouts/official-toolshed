<!--
  Toolshed: a carousel of soft cards with two round arrows. Two sections use it:
  - sh-deals: "Deals on now", the live offers with the biggest saving first (twelve at most); hidden without offers;
  - sh-new: "New in", the newest tools (ten at most).
  The row scrolls sideways (snap per card); the arrows move it by most of its width, right to left in Arabic.
-->
<template>
  <section v-if="items.length" :aria-label="title" :class="['sh-sec', 'sh-carousel', 'sh-' + kind]">
    <div class="wrap">
      <ts-shead :more="more" :sub="sub" :title="title" :to="moreTo" arrows @scroll="go" />
      <div ref="row" class="sh-hrow">
        <ly-card v-for="p in items" :key="p.id" :product="p" />
      </div>
    </div>
  </section>
</template>

<script>
import TsShead from "./TsShead.vue";
import LyCard from "../../ui/LyCard.vue";
import tsHome from "./ts-home";
import { scrollBehavior } from "../../ly";

export default {
  name: "TsRow",
  components: { TsShead, LyCard },
  mixins: [tsHome],
  computed: {
    /* the section's variant: "deals" (sh-deals) or "new" (sh-new) */
    kind() {
      return this.variant === "new" ? "new" : "deals";
    },
    items() {
      return this.kind === "new" ? this.newest.slice(0, 10) : this.offers.slice(0, 12);
    },
    title() {
      void this.region.language;
      return this.kind === "new" ? this.t("ts.home.newIn", "New in") : this.t("ts.home.dealsOn", "Deals on now");
    },
    sub() {
      void this.region.language;
      return this.kind === "new" ? "" : this.t("ts.home.dealsSub", "Live offers, biggest saving first");
    },
    more() {
      void this.region.language;
      return this.kind === "new" ? this.t("ts.home.seeAll", "See all") : this.t("ts.home.allDeals", "Shop all deals");
    },
    moreTo() {
      return this.kind === "new" ? this.newTo : this.dealsTo;
    },
  },
  methods: {
    go(dir) {
      const r = this.$refs.row;
      if (!r) return;
      const rtl = getComputedStyle(r).direction === "rtl" ? -1 : 1;
      r.scrollBy({ left: rtl * dir * r.clientWidth * 0.8, behavior: scrollBehavior() });
    },
  },
};
</script>
