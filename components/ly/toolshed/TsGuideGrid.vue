<!--
  Toolshed: posts as a magazine grid: the first ones wide (two, or one when there are three, so the row fills), the
  rest four a row; the leftovers of the last row grow so no row ends half empty (one left: full width; two: two wide;
  three: the last one wide). Each card: the cover, the date, the title and "Read the guide".
-->
<template>
  <div class="sh-gd">
    <router-link v-for="(b, i) in posts" :key="b.id" :class="['sh-gc', cls(i)]" :to="postRoute(b)">
      <span class="sh-photo"><img v-if="b.image" :src="postImg(b)" alt="" loading="lazy" /></span>
      <span class="sh-gc-b">
        <time v-if="b.created_at" :datetime="b.created_at">{{ fmtDate(b.created_at) }}</time>
        <b><bdi>{{ b.title }}</bdi></b>
        <span class="sh-read">{{ t("ts.home.readGuide", "Read the guide") }}<ly-icon name="arrow" /></span>
      </span>
    </router-link>
  </div>
</template>

<script>
import LyIcon from "../LyIcon.vue";
import { fmtDate } from "../ly";
import { postRoute } from "../../kalio/pages/kalio-journal";
import { t } from "../../kalio/i18n/kalio-i18n";

export default {
  name: "TsGuideGrid",
  components: { LyIcon },
  props: { posts: { type: Array, default: () => [] } },
  methods: {
    t,
    fmtDate,
    postRoute,
    postImg(b) {
      return window.CDN.GET_SHOP_IMAGE_PATH(b.image, null);
    },
    cls(i) {
      const n = this.posts.length;
      const bigs = n === 3 ? 1 : Math.min(2, n);
      if (i < bigs) return "big";
      const small = n - bigs;
      const r = small % 4;
      const k = i - bigs;
      if (r === 1 && k === small - 1) return "big w4";
      if (r === 2 && k >= small - 2) return "big";
      if (r === 3 && k === small - 1) return "big";
      return "";
    },
  },
};
</script>
