<!-- Toolshed: the products' brands (their own brand field) as soft tiles, each with its best seller on a small plate and
     its name; "All brands" opens the brands page. Hidden without brands. -->
<template>
  <section v-if="list.length" :aria-label="t('ts.home.brands', 'Brands')" class="sh-sec sh-brands">
    <div class="wrap">
      <ts-shead :more="t('ts.home.allBrands', 'All brands')" :title="t('ts.home.brands', 'Brands')" :to="{ name: 'TsBrands' }" />
      <div class="sh-brg">
        <router-link v-for="b in list" :key="b.name" :to="brandTo(b.name)" class="sh-bc">
          <span class="sh-plate sm"><img v-if="b.top" :src="img(b.top, true)" alt="" loading="lazy" /></span>
          <b><bdi>{{ b.name }}</bdi></b>
        </router-link>
      </div>
    </div>
  </section>
</template>

<script>
import TsShead from "./TsShead.vue";
import tsHome from "./ts-home";
import { bySells } from "../../ly";

export default {
  name: "TsBrands",
  components: { TsShead },
  mixins: [tsHome],
  computed: {
    list() {
      return this.brandNames.slice(0, 10).map((name) => ({ name, top: bySells(this.byBrand(name))[0] || null }));
    },
  },
};
</script>
