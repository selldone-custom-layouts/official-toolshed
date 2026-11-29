<!--
  Toolshed: the product card of a friendly hardware store (design toolshed.js card()). Three shapes, one look:

  - grid (default): a soft tile: the tool on a tinted plate with the saving ("Save 20%") or "Kit" / "Bare tool" (only
    from the product's own spec) on its corner and the save heart; the brand, the name (two lines), one key spec (the
    department's first filter key the product has), the price with the struck was-price and the saving, a
    full-width "Add to cart" (− n + in place) and a Compare tick (Selldone's comparison);
  - h: a horizontal card (the photo beside the name, the price and a small Add);
  - row: a compact line (photo, name, price) for the menus.

  The brand opens the brand's tools. Nothing names a product, brand or price: all from the live record.
-->
<template>
  <a v-if="variant === 'row'" :class="['sh-line', cls]" :href="href" @click.prevent="go">
    <span class="sh-pic"><img :src="thumb" alt="" decoding="async" loading="lazy" /></span>
    <span class="sh-line-b"
      ><span class="sh-line-t"><bdi>{{ product.title }}</bdi></span
      ><span class="sh-line-p"><ts-money :amount="pv.now" /><span v-if="pv.off > 0" class="sh-off sm">{{ t("ts.card.off", "{n}% off", { n: pv.off }) }}</span></span></span
    >
  </a>

  <article v-else-if="variant === 'h'" :class="['sh-hc', cls]" :style="delay != null ? { '--d': delay + 'ms' } : null">
    <div class="sh-hc-top">
      <router-link v-if="brand" :to="brandTo" class="brand-plate"><bdi>{{ brand }}</bdi></router-link>
      <span v-if="pv.off > 0" class="sh-flag">{{ t("ts.card.priceDrop", "Price drop") }}</span>
      <span v-else-if="kit" class="sh-flag sh-flag-m">{{ kitWord }}</span>
    </div>
    <h3 class="sh-hc-t">
      <router-link :to="to"><bdi>{{ product.title }}</bdi></router-link>
    </h3>
    <div class="sh-hc-g">
      <router-link :to="to" aria-hidden="true" class="sh-pic" tabindex="-1"><img :loading="eager ? 'eager' : 'lazy'" :src="img" :srcset="srcset" alt="" decoding="async" height="320" sizes="112px" width="320" @error="dropSrcset" /></router-link>
      <div class="sh-hc-i">
        <span v-if="sku" class="sh-sku" dir="ltr">{{ t("ts.card.sku", "SKU") }}# {{ sku }}</span>
        <span :class="['sh-stock', stockCls]"><ly-icon v-if="stock > 0" name="check" />{{ stockWord }}</span>
        <div class="sh-pr"><ts-money :amount="pv.now" /><span v-if="pv.off > 0" class="sh-off"><ly-icon name="tag" />{{ t("ts.card.off", "{n}% off", { n: pv.off }) }}</span></div>
        <div class="sh-hc-add"><ly-add :label="t('ts.card.add', 'Add')" :product="product" /></div>
      </div>
    </div>
  </article>

  <article v-else :class="['pc', 'sh-card', cls]" :style="delay != null ? { '--d': delay + 'ms' } : null">
    <div class="sh-card-plate">
      <router-link :to="to" aria-hidden="true" class="sh-pic" tabindex="-1">
        <img
          :loading="eager ? 'eager' : 'lazy'"
          :src="img"
          :srcset="srcset"
          alt=""
          decoding="async"
          draggable="false"
          height="640"
          sizes="(max-width: 760px) 44vw, 240px"
          width="640"
          @error="dropSrcset"
        />
      </router-link>
      <span v-if="pv.off > 0" class="sh-badge">{{ t("ts.card.savePct", "Save {n}%", { n: pv.off }) }}</span>
      <span v-else-if="kit" :class="['sh-badge', 'soft', kit.kind]">{{ kitWord }}</span>
      <button
        :aria-label="isSaved ? t('ts.card.unsave', 'Remove {name} from saved', { name: product.title }) : t('ts.card.save', 'Save {name}', { name: product.title })"
        :aria-pressed="isSaved ? 'true' : 'false'"
        :class="['sh-heart', { on: isSaved }]"
        type="button"
        @click="save"
      >
        <ly-icon name="heart" />
      </button>
      <button :aria-label="t('ly.card.quick', 'Quick view: {name}', { name: product.title })" aria-controls="qv" class="sh-qv" type="button" @click="quick($event)">
        <ly-icon name="eye" />
      </button>
    </div>
    <router-link v-if="brand" :to="brandTo" class="sh-brand"><bdi>{{ brand }}</bdi></router-link>
    <span v-else class="sh-brand"></span>
    <h3 class="pc-t sh-card-t">
      <router-link :to="to"><bdi>{{ product.title }}</bdi></router-link>
    </h3>
    <span class="sh-spec" data-shop-text><template v-if="spec"><bdi>{{ spec[0] }}</bdi>: <bdi>{{ spec[1] }}</bdi></template></span>
    <div class="sh-pr">
      <ts-money :amount="pv.now" /><s v-if="pv.was" class="was money">{{ money(pv.was) }}</s>
      <span v-if="pv.off > 0" class="sh-save">{{ t("ts.card.saveAmt", "Save {amount}", { amount: money(pv.save) }) }}</span>
    </div>
    <div class="pc-add sh-add"><ly-add :label="t('ts.card.addCart', 'Add to cart')" :product="product" /></div>
    <label class="sh-cmp">
      <span class="cbx-w"><input :checked="comparing" class="cbx" type="checkbox" @change="toggleCompare" /><ly-icon cls="cbx-i" name="check" /></span>
      <span>{{ t("ts.card.compare", "Compare") }}</span>
    </label>
  </article>
</template>

<script>
import LyIcon from "../LyIcon.vue";
import LyAdd from "../LyAdd.vue";
import TsMoney from "../toolshed/TsMoney.vue";
import { money, openQuick, priceView, productImage, productTo } from "../ly";
import { catalogueRoute, dropSrcset, productSrcset } from "../../kalio/kalio-catalog";
import { saved, toggleSaved } from "../../bakini/bakini";
import { currentCurrency } from "../../region-switcher/region";
import { keySpec, kitOf, skuOf } from "../toolshed/ts";
import { t } from "../../kalio/i18n/kalio-i18n";

export default {
  name: "LyCard",
  components: { LyIcon, LyAdd, TsMoney },
  props: {
    product: { type: Object, required: true },
    variant: { type: String, default: "grid" },
    noCat: Boolean,
    eager: Boolean,
    cls: { type: [String, Array, Object], default: "" },
    delay: { type: Number, default: null },
  },
  computed: {
    shop() {
      return this.$store.getters.getShop;
    },
    pv() {
      void currentCurrency();
      return priceView(this.shop, this.product);
    },
    to() {
      return productTo(this.product);
    },
    href() {
      return this.$router.resolve(this.to).href;
    },
    img() {
      return productImage(this.product);
    },
    thumb() {
      return productImage(this.product, 128);
    },
    srcset() {
      return productSrcset(this.product);
    },
    brand() {
      return String(this.product.brand || "").trim();
    },
    brandTo() {
      return catalogueRoute({ brand: this.brand });
    },
    sku() {
      return skuOf(this.product);
    },
    kit() {
      return kitOf(this.product);
    },
    spec() {
      return keySpec(this.product);
    },
    kitWord() {
      return this.kit?.kind === "kit" ? t("ts.kit.kit", "Kit") : t("ts.kit.bare", "Bare tool");
    },
    stock() {
      return Number(this.product.quantity) || 0;
    },
    stockCls() {
      return this.stock <= 0 ? "out" : this.stock <= 5 ? "low" : "in";
    },
    stockWord() {
      if (this.stock <= 0) return t("ts.stock.out", "Out of stock");
      if (this.stock <= 5) return t("ts.stock.low", "Only {n} left", { n: this.stock });
      return t("ts.stock.in", "In stock");
    },
    isSaved() {
      return saved[this.product.id] ?? !!this.product.wishlist;
    },
    comparing() {
      return (this.$store.getters.getProductsComparison || []).some((p) => p.id === this.product.id);
    },
  },
  methods: {
    t,
    money,
    dropSrcset,
    go() {
      this.$router.push(this.to);
    },
    quick(e) {
      openQuick(this.product, e.currentTarget);
    },
    save() {
      toggleSaved(this, this.product);
    },
    toggleCompare() {
      if (this.comparing) this.removeFromProductComparison(this.product, null);
      else this.addToProductComparison(this.product, null, true);
    },
  },
};
</script>
