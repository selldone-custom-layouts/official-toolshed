<!--
  Toolshed: the hero (design toolshed.js home()): the skin's photo in a rounded frame beside the words: a small kicker,
  the headline, the line, Shop all tools (and See the deals while the shop runs offers), then the departments with the
  most tools as chips. No search box on the photo: the header searches, the department filters do the finding (the
  owner, 25 Nov 2026). Without the photo the frame shows the best seller on its plate. On a phone the photo is square
  and sits above the words.
-->
<template>
  <section :aria-label="t('ts.home.heroAria', 'Featured')" class="sh-hero">
    <div class="wrap sh-hero-g">
      <router-link :class="['sh-hero-ph', { nophoto: !photo }]" :to="shopTo" aria-hidden="true" tabindex="-1">
        <picture v-if="photo">
          <source v-if="photoSq" :srcset="photoSq" media="(max-width: 560px)" />
          <img :src="photo" alt="" decoding="async" fetchpriority="high" />
        </picture>
        <span v-else-if="best[0]" class="sh-hero-cut"><img :src="img(best[0])" :srcset="pset(best[0])" alt="" sizes="(max-width: 760px) 70vw, 440px" @error="dropSrcset" /></span>
      </router-link>
      <div class="sh-hero-t">
        <span class="sh-kick"><ly-icon name="home" />{{ t("ts.home.heroKick", "Home and yard projects") }}</span>
        <h1>{{ t("ts.home.heroH", "Projects start here") }}</h1>
        <p>{{ t("ts.home.heroP", "Hang it, fix it, build it. Find the right tool by department, then pick it up or have it delivered.") }}</p>
        <div class="sh-hero-a">
          <router-link :to="shopTo" class="btn">{{ t("ly.home.shopAll", "Shop all tools") }}<ly-icon name="arrow" /></router-link>
          <router-link v-if="offers.length" :to="dealsTo" class="btn sh-btn-o"><ly-icon name="tag" />{{ t("ts.home.seeDeals", "See the deals") }}</router-link>
        </div>
        <nav v-if="chips.length" :aria-label="t('ts.home.popularDepts', 'Popular departments')" class="sh-hero-c">
          <router-link v-for="c in chips" :key="c.id" :to="catTo(c)" class="sh-chip"><bdi>{{ catTitle(c) }}</bdi></router-link>
        </nav>
      </div>
    </div>
  </section>
</template>

<script>
import LyIcon from "../../LyIcon.vue";
import tsHome from "./ts-home";
import { inCat } from "../../ly";

export default {
  name: "TsHero",
  components: { LyIcon },
  mixins: [tsHome],
  computed: {
    photo() {
      return this.slot("hero");
    },
    photoSq() {
      return this.slot("hero-sq");
    },
    /* the five departments with the most tools */
    chips() {
      return [...this.cats].sort((a, b) => inCat(b.id).length - inCat(a.id).length).slice(0, 5);
    },
  },
};
</script>
