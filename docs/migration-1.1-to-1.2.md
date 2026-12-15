# Migrating from 1.1 to 1.2

For `1.6.1`, update pinned SoEditor packages together. No editor configuration or content migration is required. Applications managing their own Vite installation must update it separately.

The `1.2.0` release is additive and aligns all 24 public packages. Upgrade pinned
`@soeditor/*` dependencies together. Existing Classic WYSIWYG/Source integrations
continue to work; video remains an explicit optional plugin.

Import `createCmsVideoPlugin` from `@soeditor/editor/video`, include the plugin in
your existing plugin list, and add `cmsVideo` to the toolbar. See
[video configuration](configuration.md#optional-classic-video).
Native videos save as ordinary HTML video/track elements; approved YouTube videos
save as iframes. Editing cards, coordinates and recovery UI never enter saved HTML.
Existing stored unknown or executable markup stays preserved and inert.

YouTube metadata can fill untouched title and cover fields. The suggested ratio
is 9:16 for Shorts links and 16:9 for ordinary links, not the original dimensions;
manual choices are preserved. `youtubeMetadata: false` disables enrichment.
Native flags and subtitles are now under More settings.

Whole-article preview loads approved players on demand and reuses unchanged media
across text and template refreshes. Both preview surfaces include recovery controls.
The optional `@soeditor/preview/media` entry is for trusted plugin renderers only.

Toolbar tools remain icons by default. Optional drawers use an object with `id`,
`label` and `items`; see [toolbar configuration](configuration.md). Focus leaving
WYSIWYG now captures the current selection before pending selectionchange events,
so fast keyboard formatting cannot fall back to an earlier caret.

Source, formatter, video and dialog runtimes retain demand boundaries. No backend
migration is required. Validate existing upload/picker adapters and stored CMS HTML
in the host application's normal save-and-reopen flow before deployment.

## 1.2.1 patch

Use `1.2.1` for the default CMS ESM entry. It fixes a property-mangling error in the HTML tokenizer that could hang initialization in 1.2.0. All public packages remain aligned; there are no API changes.

## 1.3.0 framework components

Upgrade all packages together to `1.3.0`. The new `@soeditor/react/cms` and
`@soeditor/vue/cms` entries wrap ClassicEditor for CMS forms; existing root
Workspace hooks remain compatible. Import the CMS stylesheet explicitly and
use an optional editor factory when enabling Source. See [framework adapters](framework-adapters.md).

## 1.4.0 default video

Upgrade the aligned package set to `1.4.0`. Classic CMS enables its video plugin and default toolbar item automatically. Use `video: false` to preserve the earlier disabled default, or `video: { allowedMediaOrigins: ['https://media.example.com'] }` to configure it. An explicit toolbar remains authoritative: include `cmsVideo` where required. Existing `createCmsVideoPlugin()` instances are not duplicated.

Self-host the entire editor `dist` directory. The global script now loads `classic-image-tools.js` on first image interaction and `video-runtime.js` on first video edit; keep their relative URLs available. Source and article preview still require the optional ESM entry. Default video metadata lookup is disabled.

## 1.5.0 CMS editing

Upgrade all packages together to `1.5.0`. Rich paste choices are opt-in through
`config: { cms: { paste: { prompt: true } } }`; existing automatic paste remains
the default. The per-operation policy and asynchronous paste-decision service
are additive. Formatting errors now include localized reasons and positions,
without changing invalid source or adding history.

Self-host the complete `dist` directory, including the first-dialog
`classic-dialogs.css` stylesheet, `link-attributes.js`, `ui-translations.js`,
`classic-link-tools.js`, `classic-block-tools.js` and `classic-paste-dialog.js`, in addition to the
existing image/video companions. These modules load only for Chinese UI or the
corresponding dialog. Cross-origin global scripts still require
`crossorigin="anonymous"` and CORS. No database migration is required.

The `1.6.0` release adds compact color menus with HEXA/RGBA/HSVA input and removes the system color dialog. Self-host the complete `dist` directory, including `classic-color-tools.js` and `classic-dialogs.css`. Existing stored HTML and commands remain compatible.
