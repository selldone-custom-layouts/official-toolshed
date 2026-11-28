<!-- Toolshed: "Guides", the shop's four newest posts as a magazine grid (Selldone's demo posts left out); hidden without
     posts. The grid is shared with the journal page (TsGuideGrid). -->
<template>
  <section v-if="posts.length" :aria-label="t('ts.ftr.guides', 'Guides')" class="sh-sec sh-guides">
    <div class="wrap">
      <ts-shead :more="t('ts.home.allGuides', 'All guides')" :sub="t('ts.home.guidesSub', 'How-tos from the shop')" :title="t('ts.ftr.guides', 'Guides')" :to="blogTo" />
      <ts-guide-grid :posts="posts" />
    </div>
  </section>
</template>

<script>
import TsShead from "./TsShead.vue";
import TsGuideGrid from "../TsGuideGrid.vue";
import tsHome from "./ts-home";
import { isDemoPost, journalPage, journalRoute } from "../../../kalio/pages/kalio-journal";

export default {
  name: "TsGuides",
  components: { TsShead, TsGuideGrid },
  mixins: [tsHome],
  data: () => ({ posts: [] }),
  computed: {
    blogTo() {
      return journalRoute();
    },
  },
  mounted() {
    journalPage({ page: 1, limit: 12 })
      .then(({ articles }) => {
        const list = (articles || []).filter((b) => !isDemoPost(b, this.shop)).sort((a, b) => String(b.created_at || "").localeCompare(String(a.created_at || "")));
        this.posts = list.slice(0, 4);
      })
      .catch(() => (this.posts = []));
  },
};
</script>
