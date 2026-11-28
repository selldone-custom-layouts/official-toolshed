<!--
  Toolshed: "Kit or bare tool?" with two tabs: Tool kits (the battery and charger come with it) and Bare tools (the
  tool only), five best sellers each, read only from the products' own spec ("Battery Included" / "Power Package").
  Shown only when the catalogue has both.
-->
<template>
  <section v-if="kits.length && bares.length" :aria-label="t('ts.home.kitOrBare', 'Kit or bare tool?')" class="sh-sec sh-kb">
    <div class="wrap">
      <ts-shead :sub="t('ts.home.kbSub', 'Starting out? Kits come with the battery and charger. Already have the battery? Save with the tool only.')" :title="t('ts.home.kitOrBare', 'Kit or bare tool?')" />
      <div :aria-label="t('ts.home.kitOrBare', 'Kit or bare tool?')" class="sh-tabs" role="tablist">
        <button v-for="x in tabs" :id="'tskb-' + x.k" :key="x.k" :aria-controls="'tskbp-' + x.k" :aria-selected="x.k === cur ? 'true' : 'false'" role="tab" type="button" @click="cur = x.k">
          <ly-icon :name="x.icon" />{{ x.label }}
        </button>
      </div>
      <div v-for="x in tabs" v-show="x.k === cur" :id="'tskbp-' + x.k" :key="x.k" :aria-labelledby="'tskb-' + x.k" class="sh-grid5" role="tabpanel">
        <ly-card v-for="p in x.items" :key="p.id" :product="p" />
      </div>
      <router-link :to="kitTo(cur)" class="sh-more sh-kb-more">{{ cur === "kit" ? t("ts.home.allKits", "All tool kits") : t("ts.home.allBare", "All bare tools") }}</router-link>
    </div>
  </section>
</template>

<script>
import LyIcon from "../../LyIcon.vue";
import TsShead from "./TsShead.vue";
import LyCard from "../../ui/LyCard.vue";
import tsHome from "./ts-home";
import { bySells } from "../../ly";

export default {
  name: "TsKitBare",
  components: { LyIcon, TsShead, LyCard },
  mixins: [tsHome],
  data: () => ({ cur: "kit" }),
  computed: {
    tabs() {
      void this.region.language;
      return [
        { k: "kit", icon: "box", label: this.t("ts.ftr.kits", "Tool kits"), items: bySells(this.kits).slice(0, 5) },
        { k: "bare", icon: "battery", label: this.t("ts.home.bare", "Bare tools"), items: bySells(this.bares).slice(0, 5) },
      ];
    },
  },
};
</script>
