<!-- Toolshed: every department with tools, in two even rows (the count halved, rounded up), each its own image (else
     its best seller) on a soft plate with its name; "All departments" opens the whole catalogue. -->
<template>
  <section v-if="cats.length" :aria-label="t('ts.home.byDept', 'Shop by department')" class="sh-sec sh-dsec">
    <div class="wrap">
      <ts-shead :more="t('ts.home.allDepts', 'All departments')" :title="t('ts.home.byDept', 'Shop by department')" :to="shopTo" />
      <div :style="{ '--n': Math.ceil(cats.length / 2) }" class="sh-dg">
        <router-link v-for="c in cats" :key="c.id" :to="catTo(c)" class="sh-dc">
          <span class="sh-plate"><img v-if="catImg(c)" :src="catImg(c)" alt="" loading="lazy" /></span>
          <b><bdi>{{ catTitle(c) }}</bdi></b>
        </router-link>
      </div>
    </div>
  </section>
</template>

<script>
import TsShead from "./TsShead.vue";
import tsHome from "./ts-home";

export default { name: "TsDepts", components: { TsShead }, mixins: [tsHome] };
</script>
