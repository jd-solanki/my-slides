---
layout: intro
theme: ./
fonts:
  sans: Inter, Rubik
  mono: Jetbrains Mono
mdc: true
---

# Top 5 Most Underrated Nuxt Components

---
layout: statement
---

# [`<NuxtErrorBoundary />`](https://nuxt.com/docs/4.x/api/components/nuxt-error-boundary){.border-none!}

::top-right::

[#5]{.text-green-500.font-mono.text-2xl}

---
layout: two-cols
---

# [Without]{.text-xl} [`<NuxtErrorBoundary />`]{.text-xl.font-mono}

![error-boundary-screenshot-before](/images/slides/example/error-boundary-screenshot-before.png){.w-300px}

::right::

# [With]{.text-xl} [`<NuxtErrorBoundary />`]{.text-xl.font-mono}

![error-boundary-screenshot-after](/images/slides/example/error-boundary-screenshot-after.png){.w-300px}

---
layout: statement
---

# [`<NuxtRouteAnnouncer />`](https://nuxt.com/docs/4.x/api/components/nuxt-route-announcer){.border-none!}

::top-right::

[#4]{.text-green-500.font-mono.text-2xl}


---
layout: iframe

# the web page source
url: https://nuxt.com/docs/4.x/api/components/nuxt-route-announcer
---

---
layout: statement
---

# [`<NuxtLoadingIndicator />`](https://nuxt.com/docs/4.x/api/components/nuxt-loading-indicator){.border-none!}

::top-right::

[#3]{.text-green-500.font-mono.text-2xl}

---
layout: center
---

![nuxt-loading-indicator-example](/images/slides/example/nuxt-loading-indicator-example.gif)

---
layout: statement
---

# `<NuxtTime />`

::top-right::

[#2]{.text-green-500.font-mono.text-2xl}

---
layout: center
---

```vue
<template>
  <!-- Basic Usage -->
  <NuxtTime :datetime="Date.now()" />
  <NuxtTime :datetime="new Date()" />
  <NuxtTime datetime="2023-06-15T09:30:00.000Z" />

  <!-- Locale -->
  <NuxtTime
    :datetime="Date.now()"
    locale="fr-FR"
  />

  <!-- Relative: Shows something like "5 minutes ago" -->
  <NuxtTime
    :datetime="Date.now() - 5 * 60 * 1000"
    relative
  />
</template>
```

---
layout: statement
---

# [`<NuxtImg />`](https://nuxt.com/docs/4.x/api/components/nuxt-img){.border-none!}

[*requires nuxt image module]{.opacity-20.text-xs.ms-14.italic}

::top-right::

[#1]{.text-green-500.font-mono.text-2xl}

---
layout: two-cols
class: mr-8
---

Install module
```shell
npx nuxt module add image
```

::right::

Usage

```vue {*}{maxHeight:'400px'}
<template>
  <!-- Basic Usage -->
  <NuxtImg src="/nuxt-icon.png" />

  <!-- Sizes -->
  <NuxtImg
    src="/logos/nuxt.png"
    sizes="100vw sm:50vw md:400px"
  />

  <!-- Placeholder Support -->
  <NuxtImg
    src="/images/nuxt.png"
    alt="image"
    width="400"
    height="400"
    :custom="true"
    v-slot="{ src, isLoaded, imgAttrs }"
  >
    <!-- Show the actual image when loaded -->
    <img
      v-if="isLoaded"
      v-bind="imgAttrs"
      :src="src"
    >

    <!-- Show a placeholder while loading -->
    <img
      v-else
      src="https://placehold.co/400x400"
      alt="placeholder"
    >
  </NuxtImg>
</template>
```

---
layout: author
---