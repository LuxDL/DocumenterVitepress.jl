# CSS Styling

DocumenterVitepress contains several CSS files, which all belong in the `docs/src/.vitepress/theme/` folder:

```
MyPackage.jl
├── CHANGELOG.md
├── docs
│   ├── src
│   │   ├── .vitepress
│   │   │   └── theme
│   │   │       ├── style.css
│   │   │       ├── docstrings.css
│   │   │       └── overrides.css
│   │   └── ...
│   ├── make.jl
│   └── ...
└── ...
```

If you are happy with DocumenterVitepress's defaults, you do not need to provide these files, as DocumenterVitepress will copy the default CSS files from the package, which can be found here:

- [`style.css`](https://github.com/LuxDL/DocumenterVitepress.jl/blob/main/template/src/.vitepress/theme/style.css)
- [`docstrings.css`](https://github.com/LuxDL/DocumenterVitepress.jl/blob/main/template/src/.vitepress/theme/docstrings.css)
- [`overrides.css`](https://github.com/LuxDL/DocumenterVitepress.jl/blob/main/template/src/.vitepress/theme/overrides.css)

However, if you want to customise the appearance of your site, you can provide your own versions of these files.

For small changes it is easiest to modify `overrides.css`, which by default is empty, and is loaded after the other CSS files.
This lets you apply overrides to the defaults without having to copy the entire `style.css` or `docstrings.css` files.

Note that Vitepress itself also contains a number of style sheets which are not part of DocumenterVitepress (see [the Vitepress docs](https://vitepress.dev/guide/custom-theme) for more info).
Modifying the style sheets here will also allow you to override the default Vitepress styles if you want to do so.

## Layout options

For example, to increase the available space for your content, you can add the following to `overrides.css`:

```css
.VPDoc.has-aside .content-container {
  max-width: 100% !important;
}
.aside {
  max-width: 200px !important;
  padding-left: 0 !important;
}
.VPDoc {
  padding-top: 15px !important;
  padding-left: 5px !important;

}
/* This one does the right menu */

.VPDocOutlineItem li {
  text-overflow: ellipsis;
  overflow: hidden;
  white-space: nowrap;
  max-width: 200px;
}

.VPNavBar .title {
  text-overflow: ellipsis;
  overflow: hidden;
  white-space: nowrap;
}

@media (max-width: 960px) {
  .VPDoc {
    padding-left: 25px !important;  
  }
}

```

## All available space

The following settings allows your content to fill out all available space on screen.

```css
/* https://bddxg.top/article/note/vitepress优化/一些细节上的优化.html#文档页面调整-加宽 */

@media (min-width: 1440px) {
  .VPSidebar {
    padding-left: 20px !important;
    width: 250px !important;
  }
  .VPNavBar .title {
    padding-left: 15px !important;
    width: 230px !important;
  }
  .VPContent.has-sidebar {
    padding-left: 250px !important;
    padding-right: 5vw !important;
  }
  .VPNavBar .curtain {
    width: 100% !important;
  }
  .VPDoc {
    padding: 32px 0 0 !important;
  }
  .VPNavBar.has-sidebar .content {
    padding-left: 250px !important;
    padding-right: 20px !important;
  }
  
  .VPNavBar .divider {
    padding-left: 250px !important;
  }
}

@media (min-width: 960px) {
  .VPDoc {
    padding: 32px 32px 0 10 !important;
  }
  .VPContent.has-sidebar {
    padding-left: 255px !important;
  }
}

.VPNavBar {
  padding-right: 0px !important;
}

.VPDoc.has-aside .content-container {
  max-width: 100% !important;
}
.aside {
  max-width: 200px !important;
  padding-left: 0 !important;
}

/* This one does the right menu */

.VPDocOutlineItem li {
  text-overflow: ellipsis;
  overflow: hidden;
  white-space: nowrap;
  max-width: 200px;
}

.VPNavBar .title {
  text-overflow: ellipsis;
  overflow: hidden;
  white-space: nowrap;
}

```

## Colors

Vitepress (and thus DocumenterVitepress) use CSS variables to define colors, which can be modified in `overrides.css` to change the color scheme of your site.

For example, the primary text color is `--vp-c-text-1`, which you can set to a different value if desired.
The colors here correspond to light and dark mode respectively.

```css
:root {
    --vp-c-text-1: #000000;
}

.dark {
    --vp-c-text-1: #ffffff;
}
```

To see a full list of available CSS variables, see [the Vitepress source code](https://github.com/vuejs/vitepress/blob/main/src/client/theme-default/styles/vars.css).

## Site-wide announcement banner

Use VitePress's [`layout-top` slot](https://vitepress.dev/guide/extending-default-theme#layout-slots) to show an announcement above the navigation on pages that use the default layout.
Create `docs/src/.vitepress/theme/AnnouncementBanner.vue`:

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'

const banner = ref<HTMLElement | null>(null)
let observer: ResizeObserver | undefined

onMounted(() => {
  const element = banner.value
  if (!element) return

  const updateHeight = () => document.documentElement.style.setProperty(
    '--vp-layout-top-height', `${element.getBoundingClientRect().height}px`,
  )
  updateHeight()
  observer = new ResizeObserver(updateHeight)
  observer.observe(element)
})

onUnmounted(() => {
  observer?.disconnect()
  document.documentElement.style.removeProperty('--vp-layout-top-height')
})
</script>

<template>
  <aside ref="banner" class="announcement" aria-label="Announcement">
    Preview documentation: APIs may change.
  </aside>
</template>

<style scoped>
.announcement {
  position: fixed;
  inset: 0 0 auto;
  z-index: var(--vp-z-index-layout-top);
  padding: 0.5rem 1rem;
  background: var(--vp-c-bg-soft);
  color: var(--vp-c-text-1);
  border-bottom: 1px solid var(--vp-c-divider);
  text-align: center;
}
</style>
```

In `docs/src/.vitepress/theme/index.ts`, add this import. If you do not have an `index.ts` yet, start from the [DocumenterVitepress theme template](https://github.com/LuxDL/DocumenterVitepress.jl/blob/main/template/src/.vitepress/theme/index.ts).

```ts
import AnnouncementBanner from './AnnouncementBanner.vue'
```

Add this entry to the existing slots object in `h(DefaultTheme.Layout, null, { ... })`:

```ts
'layout-top': () => h(AnnouncementBanner),
```

Keep the existing imports, other slots and `enhanceApp` hook; do not replace the theme entry point.
If the theme already uses `layout-top`, add the banner to that slot rather than defining it a second time.
The component measures its height after mounting so navigation and content leave room for it, even if the text wraps.

## More

Other attributes can also be modified there, i.e., font family, etc.
