<!--
  Toolshed: two department spotlights (the two departments that sell most): the skin's photo of the department in a
  tall rounded frame with its name, its own line and "Shop the department", beside its four best sellers as soft mini
  cards; the second one mirrors. Without the skin's photo the frame shows the department's own image on its plate.
-->
<template>
  <section v-if="spots.length" :aria-label="t('ts.home.spotAria', 'Department spotlights')" class="sh-sec sh-spots">
    <div class="wrap">
      <div v-for="(s, i) in spots" :key="s.cat.id" :class="['sh-spot', { flip: i % 2 }]">
        <router-link :class="['sh-spot-ph', { nophoto: !s.photo }]" :to="catTo(s.cat)">
          <img v-if="s.photo" :src="s.photo" alt="" loading="lazy" />
          <span v-else-if="catImg(s.cat)" class="sh-spot-cut"><img :src="catImg(s.cat)" alt="" loading="lazy" /></span>
          <span class="sh-spot-t">
            <b><bdi>{{ catTitle(s.cat) }}</bdi></b>
            <small v-if="s.cat.description" data-shop-text dir="auto">{{ s.cat.description }}</small>
            <span class="btn sm sh-btn-w">{{ t("ts.home.shopDept", "Shop the department") }}<ly-icon name="arrow" /></span>
          </span>
        </router-link>
        <div class="sh-spot-g">
          <ly-card v-for="p in s.items" :key="p.id" :product="p" />
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import LyIcon from "../../LyIcon.vue";
import LyCard from "../../ui/LyCard.vue";
import tsHome from "./ts-home";
import { bySells, inCat } from "../../ly";

export default {
  name: "TsSpots",
  components: { LyIcon, LyCard },
  mixins: [tsHome],
  computed: {
    spots() {
      const sells = (c) => inCat(c.id).reduce((s, p) => s + (Number(p.sell) || 0), 0);
      return [...this.cats]
        .filter((c) => inCat(c.id).length >= 4)
        .sort((a, b) => sells(b) - sells(a) || inCat(b.id).length - inCat(a.id).length)
        .slice(0, 2)
        .map((c) => ({ cat: c, photo: this.colPhoto(c), items: bySells(inCat(c.id)).slice(0, 4) }));
    },
  },
};
</script>
