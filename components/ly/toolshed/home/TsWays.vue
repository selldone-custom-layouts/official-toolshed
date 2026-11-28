<!--
  Toolshed: how the tools reach the buyer, as cards on the tint band, all from the shop's live settings: the pickup
  point (only with one: its name and address, the skin's pickup photo), the door delivery way (its title and line, the
  skin's delivery photo) and cash on delivery (only when the shop takes it). A card whose way the shop does not run is
  left out; without any the band hides.
-->
<template>
  <section v-if="cards.length" :aria-label="t('ts.home.waysAria', 'Pickup, delivery and payment')" class="sh-svcband">
    <div class="wrap">
      <div :class="['sh-svc-g', 'n' + cards.length]">
        <router-link v-for="c in cards" :key="c.k" :to="c.to" :class="['sh-way', { plain: !c.photo }]">
          <span v-if="c.photo" class="sh-way-ph"><img :src="c.photo" alt="" loading="lazy" /></span>
          <span v-else class="sh-disc"><ly-icon :name="c.icon" /></span>
          <span class="sh-way-b">
            <span class="sh-kick"><ly-icon :name="c.icon" />{{ c.kick }}</span>
            <b><bdi>{{ c.title }}</bdi></b>
            <small><bdi>{{ c.line }}</bdi></small>
            <span class="sh-way-go">{{ c.go }}<ly-icon name="arrow" /></span>
          </span>
        </router-link>
      </div>
    </div>
  </section>
</template>

<script>
import LyIcon from "../../LyIcon.vue";
import tsHome from "./ts-home";
import { pickupName } from "../../ly";

export default {
  name: "TsWays",
  components: { LyIcon },
  mixins: [tsHome],
  computed: {
    cards() {
      void this.region.language;
      const out = [];
      const p = this.point;
      if (p) {
        out.push({
          k: "pickup",
          icon: "store",
          kick: this.t("ts.home.pickup", "Pickup"),
          title: pickupName(p),
          line: [p.address, p.city].filter(Boolean).join(", "),
          go: this.t("ts.home.seePoint", "See the pickup point"),
          to: { name: "TsPickup" },
          photo: this.slot("promo-pickup"),
        });
      }
      const door = this.doorWays.find((w) => !this.isLocalWay(w)) || this.doorWays[0];
      if (door) {
        out.push({
          k: "door",
          icon: this.wayIcon(door.type),
          kick: this.t("ts.home.delivery", "Delivery"),
          title: door.title,
          line: this.note(door),
          go: this.t("ts.home.howDelivery", "How delivery works"),
          to: { name: "TsDelivery" },
          photo: this.slot("promo-delivery"),
        });
      }
      if (this.cod) {
        out.push({
          k: "cod",
          icon: "cash",
          kick: this.t("ts.home.payment", "Payment"),
          title: this.t("ly.pay.cod", "Cash on delivery"),
          line: this.t("ts.home.codLine", "Pay when your order arrives"),
          go: this.t("ts.home.waysToPay", "Ways to pay"),
          to: { name: "TsDelivery" },
          photo: null,
        });
      }
      return out;
    },
  },
};
</script>
