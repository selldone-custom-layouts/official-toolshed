<!--
  Toolshed: an amount in the visitor's currency, written plainly ("$127.20"), kept as one left-to-right piece.
-->
<template>
  <span class="money sh-money" dir="ltr">{{ text }}</span>
</template>

<script>
import { money } from "../ly";
import { currentCurrency } from "../../region-switcher/region";

export default {
  name: "TsMoney",
  props: { amount: { type: Number, default: 0 } },
  computed: {
    text() {
      void currentCurrency();
      return money(this.amount);
    },
  },
};
</script>
