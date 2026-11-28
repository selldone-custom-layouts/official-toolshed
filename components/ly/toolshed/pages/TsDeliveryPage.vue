<!--
  Toolshed (from Depot): delivery and returns, from the shop's own settings: each delivery way the shop runs (its name, where it
  reaches, its fee or "free", its windows and days, cash on delivery), the pickup point (only with one), the ways to
  pay (the shop's gateways) and how a return starts (from the order page). Nothing invented: a way without windows
  says nothing about windows; no fee is guessed.
-->
<template>
  <div class="ly sh-page sh-help-p">
    <div class="wrap sh-lwrap">
      <nav :aria-label="t('ts.ls.crumbs', 'Breadcrumb')" class="sh-crumbs">
        <router-link :to="{ path: '/' }">{{ t("ts.ls.home", "Home") }}</router-link><ly-icon cls="sep" name="right" /><span aria-current="page">{{ t("ts.hdr.delivery", "Delivery and returns") }}</span>
      </nav>
      <div class="sh-lhead plain">
        <h1 class="sh-lh1">{{ t("ts.hdr.delivery", "Delivery and returns") }}</h1>
        <p class="sh-ld">{{ t("ts.dl.lead", "How your order reaches you, what it costs and how to return it. The fee for your address is always shown at checkout before you pay.") }}</p>
      </div>

      <section :aria-label="t('ts.dl.ways', 'Delivery ways')" class="sh-psec sh-dl">
        <h2 class="sh-h">{{ t("ts.dl.ways", "Delivery ways") }}</h2>
        <div v-if="ways.length" class="sh-dl-g">
          <article v-for="w in ways" :key="w.id" class="sh-dl-c">
            <span class="sh-disc"><ly-icon :name="wayIcon(w.type)" /></span>
            <div>
              <h3><bdi>{{ w.title }}</bdi></h3>
              <p class="sh-ld">{{ note(w) }}</p>
              <dl>
                <div><dt>{{ t("ts.dl.fee", "Fee") }}</dt><dd>{{ fee(w) }}</dd></div>
                <div v-if="w.windows.length"><dt>{{ t("ts.dl.windows", "Delivery windows") }}</dt><dd>{{ w.windows.map(windowWord).join(", ") }}</dd></div>
                <div v-if="w.cod"><dt>{{ t("ts.dl.payment", "Payment") }}</dt><dd>{{ t("ly.pay.cod", "Cash on delivery") }}</dd></div>
              </dl>
              <router-link v-if="w.pickup" :to="{ name: 'TsPickup' }" class="qlink">{{ t("ts.dl.seePoint", "See the pickup point") }}<ly-icon name="arrow" /></router-link>
            </div>
          </article>
        </div>
        <ly-empty v-else :text="t('ts.dl.noneP', 'The shop shows its delivery ways at checkout.')" :title="t('ts.dl.noneT', 'Delivery ways come at checkout')" icon="truck" />
      </section>

      <section v-if="gateways.length" :aria-label="t('ts.dl.pay', 'Ways to pay')" class="sh-psec">
        <h2 class="sh-h">{{ t("ts.dl.pay", "Ways to pay") }}</h2>
        <ul class="sh-buy-n sh-dl-pay">
          <li v-for="g in gateways" :key="g.code || g.name"><ly-icon name="cash" /><span><b>{{ payName(g) }}</b><small v-if="g.description" data-shop-text dir="auto">{{ g.description }}</small></span></li>
        </ul>
      </section>

      <section :aria-label="t('ts.dl.returns', 'Returns')" class="sh-psec">
        <h2 class="sh-h">{{ t("ts.dl.returns", "Returns") }}</h2>
        <div class="sh-dl-r">
          <p>{{ t("ts.dl.returnsP", "Returns follow the shop's return policy for each product. To start a return or ask about one, open your order and message the shop from the order page.") }}</p>
          <router-link :to="{ name: r.HISTORY_ORDERS_PHYSICAL }" class="btn sm">{{ t("ts.dl.myOrders", "Your orders") }}</router-link>
        </div>
      </section>
    </div>
  </div>
</template>

<script>
import LyIcon from "../../LyIcon.vue";
import LyEmpty from "../../ui/LyEmpty.vue";
import { deliveryWays, money, payName, shopFacts, wayIconOf } from "../../ly";
import { windowWord } from "../../buy/ly-cart";
import { regionState } from "../../../region-switcher/region";
import { wayNote } from "../ts";
import { t } from "../../../kalio/i18n/kalio-i18n";

export default {
  name: "TsDeliveryPage",
  components: { LyIcon, LyEmpty },
  data: () => ({ region: regionState }),
  computed: {
    shop() {
      return this.$store.getters.getShop;
    },
    r() {
      return window.$storefront.routes;
    },
    ways() {
      return deliveryWays(this.shop);
    },
    gateways() {
      return shopFacts(this.shop).gateways || [];
    },
  },
  created() {
    this.setPageTitle?.(t("ts.hdr.delivery", "Delivery and returns"));
  },
  methods: {
    t,
    payName,
    windowWord,
    wayIcon: wayIconOf,
    note(w) {
      void this.region.language;
      return wayNote(w, t);
    },
    fee(w) {
      void this.region.currency;
      if (w.free || (!w.fee && !w.freeOver)) return t("ts.pk.free", "Free");
      const base = w.fee ? money(w.fee) : t("ts.dl.atCheckout", "Shown at checkout");
      return w.freeOver ? t("ts.dl.freeOver", "{fee}, free over {amount}", { fee: base, amount: money(w.freeOver, true) }) : base;
    },
  },
};
</script>
