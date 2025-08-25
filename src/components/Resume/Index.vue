<template>
  <main>
    <p>{{ labelVisual }}</p>
    <h2 :class="{ 'red': isNegative, 'green': !isNegative }">{{ amountCurrency }}</h2>
    <div class="graphic">
      <slot name="graphic"></slot>
    </div>
    <div class="action">
      <slot name="action"></slot>
    </div>
  </main>
</template>

<script>
import { computed } from 'vue';

const currencyFormatter = new Intl.NumberFormat("es-AR", {
  style: "currency",
  currency: "ARS",
});


export default {
  props: {
    totalLabel: {
      type: String,
    },
    label: {
      type: String,
      default: null,
    },
    totalAmount: {
      type: Number,
    },
    amount: {
      type: Number,
      default: null,
    },
  },
  computed: {
    labelVisual() {
      return this.label !== null ? this.label : this.totalLabel;
    },
    amountVisual() {
      return this.amount !== null ? this.amount : this.totalAmount;
    },
    amountCurrency() {
      return currencyFormatter.format(this.amountVisual);
    },
    isNegative() {
      return this.amountVisual < 0;
    },
  },
};

</script>


<style scoped>
main {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  width: 100%;
}

h2,
p {
  margin: 0;
  text-align: center;
}

h2 {
  margin-top: 14px;
}

.graphic {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  padding: 48px 24px;
  box-sizing: border-box;
}

.red {
  color: red;
}

.green {
  color: green;
}
</style>