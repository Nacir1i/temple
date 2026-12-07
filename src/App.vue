<script setup lang="ts">
import {
  rand,
  useTransition,
  TransitionPresets,
  useElementBounding,
} from "@vueuse/core";
import { nextTick, ref, shallowRef, useTemplateRef } from "vue";

const duration = 300;

const targetOffset = shallowRef([0, 0]);
const offset = useTransition(targetOffset, {
  duration,
  transition: TransitionPresets.easeOutExpo,
});

const clicks = ref(0);
const revealed = ref(false);
const flower = useTemplateRef("flower");
const waveOrigin = ref("50% 50%");

const page = useTemplateRef("page");
const noButton = useTemplateRef("noButton");
const pageBounds = useElementBounding(page);
const noButtonBounds = useElementBounding(noButton);

function accept(event: MouseEvent) {
  if (clicks.value >= 3 || !(event.currentTarget instanceof HTMLButtonElement))
    return;
  const rect = event.currentTarget.getBoundingClientRect();
  waveOrigin.value = `${rect.left + rect.width / 2}px ${rect.top + rect.height / 2}px`;
  clicks.value++;
}

async function finishReveal() {
  revealed.value = true;
  await nextTick();
  flower.value?.focus();
}

function clamp(value: number, min: number, max: number) {
  return Math.min(Math.max(value, min), max);
}

function rejectHover() {
  const movement = 100;

  const nextX = targetOffset.value[0] + rand(-movement, movement);
  const nextY = targetOffset.value[1] + rand(-movement, movement);

  const currentX = targetOffset.value[0];
  const currentY = targetOffset.value[1];

  const minX = pageBounds.left.value - noButtonBounds.left.value + currentX;
  const maxX = pageBounds.right.value - noButtonBounds.right.value + currentX;
  const minY = pageBounds.top.value - noButtonBounds.top.value + currentY;
  const maxY = pageBounds.bottom.value - noButtonBounds.bottom.value + currentY;

  targetOffset.value = [clamp(nextX, minX, maxX), clamp(nextY, minY, maxY)];
}
</script>

<template>
  <div
    ref="page"
    class="w-screen h-screen flex justify-center items-center bg-pink-200"
  >
    <div
      v-if="!revealed"
      :inert="clicks === 3"
      class="flex gap-4 bg-pink-300 rounded-lg border border-pink-600 p-3 flex-col"
    >
      <p>Hello Salma ❤️</p>

      <p>Do you like me ?</p>

      <div class="flex gap-4 flex-1">
        <button
          class="relative p-1 bg-green-300 rounded-lg border border-green-700"
          @click="accept"
        >
          <span
            v-if="clicks"
            :key="clicks"
            class="pointer-events-none absolute -inset-px rounded-[inherit] border-2 border-[#be185d] animate-yes-pulse motion-reduce:animate-quiet-pulse"
            aria-hidden="true"
          ></span>
          Yes, indeed
        </button>
        <button
          ref="noButton"
          class="p-1 bg-red-300 rounded-lg border border-red-700"
          @mouseenter="rejectHover"
          @click="rejectHover"
          :style="{ transform: `translate(${offset[0]}px, ${offset[1]}px)` }"
        >
          No
        </button>
      </div>
    </div>

    <figure
      v-if="clicks === 3"
      ref="flower"
      class="flower-scene content-center gap-2"
      :class="{
        'animate-flower-wave motion-reduce:animate-quiet-reveal': !revealed,
      }"
      :style="{ '--origin': waveOrigin }"
      tabindex="-1"
      @animationend.self="finishReveal"
    >
      <img src="./assets/amaryllis.svg" alt="A crimson amaryllis in bloom" />
      <figcaption class="text-sm text-rose-900">
        Amaryllis flower just for you ❤️
      </figcaption>
    </figure>
  </div>
</template>
