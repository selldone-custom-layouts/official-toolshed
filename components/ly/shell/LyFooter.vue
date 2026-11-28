<!--
  Toolshed: the friendly footer (design toolshed.js footer()):

  - the help cards on the family tint: Track order, Delivery and returns, the pickup point (only with one) and Contact
    us, each a rounded card with its round icon;
  - the body: the house glyph and the wordmark with one line about the shop, then Shop (all tools, deals, brands,
    compare, tool kits when the products' own spec has kits), Departments (the first six), Help (delivery and returns,
    the pickup point, track order, help and FAQ, contact) and About us (about, guides, terms, privacy);
  - the Theme band (the owner's rule of 10 November 2026: palettes, a custom colour and Light / Dark, only in the
    footer, only on the Layout's showcase shop);
  - the legal row: the copyright, the shop's social links, Selldone's cookie settings and the "made with" credit.
-->
<template>
  <div class="ly ly-ftrwrap">
    <footer class="ftr sh-foot">
      <div class="sh-foot-help">
        <nav :aria-label="t('ts.hdr.help', 'Help')" class="wrap sh-help">
          <router-link v-for="h in helpCards" :key="h.k" :to="h.to"><span class="sh-disc"><ly-icon :name="h.icon" /></span><b>{{ h.label }}</b><ly-icon cls="chev" name="right" /></router-link>
        </nav>
      </div>

      <div class="wrap sh-foot-in">
        <div class="sh-foot-brand">
          <router-link :to="{ path: '/' }" class="sh-logo"><span aria-hidden="true" class="sh-mark"><ly-icon name="home" /></span><span class="ftr-wm"><bdi>{{ shopName }}</bdi></span></router-link>
          <p>{{ t("ts.ftr.line", "Tools for the jobs around the house and yard. Pick it up or have it delivered, and pay when it arrives.") }}</p>
        </div>
        <nav :aria-label="t('ly.ftr.shop', 'Shop')" class="ftr-col">
          <h3>{{ t("ly.ftr.shop", "Shop") }}</h3>
          <ul class="ftr-l">
            <li><router-link :to="shopTo">{{ t("ts.ftr.allTools", "Shop all tools") }}</router-link></li>
            <li><router-link :to="dealsTo">{{ t("ly.hdr.deals", "Deals") }}</router-link></li>
            <li v-if="hasBrands"><router-link :to="{ name: 'TsBrands' }">{{ t("ts.hdr.brands", "Brands") }}</router-link></li>
            <li><router-link :to="{ name: r.COMPARISON_PAGE }">{{ t("ts.ftr.compare", "Compare") }}</router-link></li>
            <li v-if="hasKits"><router-link :to="kitsTo">{{ t("ts.ftr.kits", "Tool kits") }}</router-link></li>
          </ul>
        </nav>
        <nav v-if="cats.length" :aria-label="t('ts.hdr.departments', 'Departments')" class="ftr-col">
          <h3>{{ t("ts.hdr.departments", "Departments") }}</h3>
          <ul class="ftr-l">
            <li v-for="c in cats.slice(0, 6)" :key="c.id">
              <router-link :to="catTo(c)"><bdi>{{ catTitle(c) }}</bdi></router-link>
            </li>
          </ul>
        </nav>
        <nav :aria-label="t('ts.hdr.help', 'Help')" class="ftr-col">
          <h3>{{ t("ts.hdr.help", "Help") }}</h3>
          <ul class="ftr-l">
            <li><router-link :to="{ name: 'TsDelivery' }">{{ t("ts.hdr.delivery", "Delivery and returns") }}</router-link></li>
            <li v-if="point"><router-link :to="{ name: 'TsPickup' }">{{ t("ts.hdr.pickupPoint", "Pickup point") }}</router-link></li>
            <li><router-link :to="{ name: r.HISTORY_ORDERS_PHYSICAL }">{{ t("ts.hdr.track", "Track order") }}</router-link></li>
            <li><router-link :to="faqTo">{{ t("ts.hdr.faq", "Help and FAQ") }}</router-link></li>
            <li><router-link :to="{ name: r.SHOP_CONTACT_US }">{{ t("ts.ftr.contact", "Contact us") }}</router-link></li>
          </ul>
        </nav>
        <nav :aria-label="t('ts.ftr.aboutUs', 'About us')" class="ftr-col">
          <h3>{{ t("ts.ftr.aboutUs", "About us") }}</h3>
          <ul class="ftr-l">
            <li><router-link :to="{ name: r.SHOP_PROFILE_PAGE_ABOUT_US }">{{ t("ts.ftr.about", "Our shop") }}</router-link></li>
            <li><router-link :to="blogTo">{{ t("ts.ftr.guides", "Guides") }}</router-link></li>
            <li><router-link :to="{ name: r.SHOP_PROFILE_PAGE_TERMS }">{{ t("ts.ftr.terms", "Terms of service") }}</router-link></li>
            <li><router-link :to="{ name: r.SHOP_PROFILE_PAGE_PRIVACY }">{{ t("ts.ftr.privacy", "Privacy policy") }}</router-link></li>
          </ul>
        </nav>
      </div>

      <!-- The theme switcher (the owner, 10 November 2026: in the footer on every Layout), only on the showcase shop. -->
      <div v-if="theme.enabled" class="dts-row">
        <div class="wrap dts-in"><theme-switcher-row /></div>
      </div>

      <div class="ftr-bot">
        <div class="wrap fb-in">
          <span>© {{ year }} <bdi>{{ shopName }}</bdi></span>
          <div class="fb-end">
            <s-storefront-social-buttons class="ly-social"></s-storefront-social-buttons>
            <s-footer-section-gdpr class="ly-gdpr"></s-footer-section-gdpr>
            <s-footer-section-selldone class="ly-made"></s-footer-section-selldone>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
import LyIcon from "../LyIcon.vue";
import ThemeSwitcherRow from "../../theme-switcher/ThemeSwitcherRow.vue";
import { themeState } from "../../theme-switcher/theme-switcher";
import SStorefrontSocialButtons from "@selldone/components-vue/storefront/social/SStorefrontSocialButtons.vue";
import SFooterSectionGdpr from "@selldone/components-vue/storefront/footer/section/gdpr/SFooterSectionGdpr.vue";
import SFooterSectionSelldone from "@selldone/components-vue/storefront/footer/section/selldone/SFooterSectionSelldone.vue";
import { catTitle, catTo, deliveryWays, loadDm, ly, shopFacts, wayIconOf } from "../ly";
import { catalogueRoute, dealsRoute } from "../../kalio/kalio-catalog";
import { journalRoute } from "../../kalio/pages/kalio-journal";
import { currencies, regionState } from "../../region-switcher/region";
import { brands, firstPickupPoint, kitOf, wayNote } from "../toolshed/ts";
import { t } from "../../kalio/i18n/kalio-i18n";

export default {
  name: "LyFooter",
  components: { LyIcon, ThemeSwitcherRow, SStorefrontSocialButtons, SFooterSectionGdpr, SFooterSectionSelldone },
  data: () => ({ theme: themeState, ly, region: regionState }),
  computed: {
    shop() {
      return this.$store.getters.getShop;
    },
    r() {
      return window.$storefront.routes;
    },
    facts() {
      return shopFacts(this.shop);
    },
    ways() {
      return deliveryWays(this.shop);
    },
    cod() {
      const f = this.facts;
      return !!(f.gateway?.cod || (f.gateways || []).some((g) => g.cod) || this.ways.some((w) => w.cod));
    },
    codLine() {
      void this.region.language;
      const n = currencies().length;
      return n > 1 ? t("ts.ftr.codN", "In {n} currencies", { n }) : t("ts.ftr.cod1", "Pay when your order arrives");
    },
    point() {
      return firstPickupPoint(this.shop);
    },
    shopName() {
      const n = this.shop?.title || "";
      return n.charAt(0).toUpperCase() + n.slice(1);
    },
    year() {
      return new Date().getFullYear();
    },
    cats() {
      return this.ly.cats;
    },
    hasBrands() {
      return brands().length > 0;
    },
    hasKits() {
      return this.ly.products.some((p) => kitOf(p)?.kind === "kit");
    },
    shopTo() {
      return catalogueRoute({ sort: "featured" });
    },
    dealsTo() {
      return dealsRoute();
    },
    kitsTo() {
      return catalogueRoute({ kit: "kit" });
    },
    blogTo() {
      return journalRoute();
    },
    /* Track order, delivery and returns, the pickup point (only with one), contact */
    helpCards() {
      void this.region.language;
      const r = this.r;
      return [
        { k: "track", icon: "order", label: t("ts.hdr.track", "Track order"), to: { name: r.HISTORY_ORDERS_PHYSICAL } },
        { k: "delivery", icon: "truck", label: t("ts.hdr.delivery", "Delivery and returns"), to: { name: "TsDelivery" } },
        this.point ? { k: "pickup", icon: "store", label: t("ts.hdr.pickupPoint", "Pickup point"), to: { name: "TsPickup" } } : null,
        { k: "contact", icon: "chat", label: t("ts.ftr.contact", "Contact us"), to: { name: r.SHOP_CONTACT_US } },
      ].filter(Boolean);
    },
    faqTo() {
      return this.$router.hasRoute("ShopFAQ") ? { name: "ShopFAQ" } : { name: this.r.SHOP_CONTACT_US };
    },
  },
  created() {
    loadDm();
  },
  methods: {
    t,
    catTitle,
    catTo,
    wayIcon: wayIconOf,
    note(w) {
      void this.region.language;
      return wayNote(w, t);
    },
  },
};
</script>
