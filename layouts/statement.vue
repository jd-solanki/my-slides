<template>
  <div class="slidev-layout statement">
    <div class="flex flex-col items-center justify-center w-full h-full">
      <div class="flex flex-col">
        <div>
          <slot name="top-left" />
        </div>
        <div class="text-right">
          <slot name="top-right">
            <p>Right</p>
          </slot>
        </div>
        <div class="col-span-2">
          <slot />
        </div>
        <div>
          <slot name="bottom-left" />
        </div>
        <div class="text-right">
          <slot name="bottom-right" />
        </div>
      </div>
    </div>
  </div>
</template>
