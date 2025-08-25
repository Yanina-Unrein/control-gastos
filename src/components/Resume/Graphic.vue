<template>
    <div>
        <svg
            @touchstart="tap"
            @touchmove="tap"
            @touchend="untap"
            viewBox="0 0 300 200"
        >
            <line
                stroke="#c4c4c4"
                stroke-width="2"
                x1="0"
                :y1="zero"
                x2="300"
                :y2="zero"
            />
            <polyline
                fill="none"
                stroke="#0689B0"
                stroke-width="2"
                :points="points"
            />
            <line
                v-show="showPointer"
                stroke="#04b500"
                stroke-width="2"
                :x1="pointer"
                y1="0"
                :x2="pointer"
                y2="200"
            />
        </svg>
        <p>Últimos 30 días</p>
    </div>
</template>

<script setup>
import { ref, toRefs, defineProps, defineEmits, computed, watch } from 'vue';

const props = defineProps({
    amounts: {
        type: Array,
        default: () => [],
    }
});

const { amounts } = toRefs(props);

const amountToPixels = (amount) => {
    if (!amounts.value.length) return 200; // ← cuando no hay datos, línea base abajo

    const min = Math.min(...amounts.value);
    const max = Math.max(...amounts.value);

    const range = Math.abs(max) + Math.abs(min);
    if (range === 0) return 100; // ← todos los valores son iguales → línea al medio

    const amountAbs = amount + Math.abs(min);
    return 200 - ((amountAbs * 100) / range) * 2;
}

const zero = computed(() => {
    return amountToPixels(0);
});

const points = computed(() => {
    if (!amounts.value.length) return "0,200"; // ← polyline vacío válido

    const total = amounts.value.length;
    return amounts.value.reduce((points, amount, i) => {
        const x = (300 / total) * (i + 1);
        const y = amountToPixels(amount);
        return `${points} ${x},${y}`;
    }, `0, ${amountToPixels(amounts.value[0])}`);
});

const showPointer = ref(false);
const pointer = ref(0);

const emit = defineEmits(["select"]);

watch(pointer, (value) => {
    if (!amounts.value.length) return;
    const step = 300 / amounts.value.length;
    const index = Math.ceil(value / step);
    if (index < 1 || index > amounts.value.length) return;
    emit("select", amounts.value[index - 1]);
});

const tap = ({ target, touches }) => {
    showPointer.value = true;
    const elementWidth = target.getBoundingClientRect().width;
    const elementX = target.getBoundingClientRect().x;
    const touchX = touches[0].clientX;
    pointer.value = ((touchX - elementX) * 300) / elementWidth;
}

const untap = () => {
    showPointer.value = false;
}
</script>

<style scoped>
svg {
  width: 100%;
}
p {
  text-align: center;
}
</style>