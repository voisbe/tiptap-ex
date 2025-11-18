# CLAUDE.md - AI Assistant Guide for tiptap-ex

## Project Overview

**tiptap-ex** is a Quasar Framework (v2.6.0) project built with Vue 3 that demonstrates TipTap rich text editor integration with custom extensions. The project focuses on creating custom node views and interactive components within the TipTap editor ecosystem.

**Key Technologies:**
- **Frontend Framework:** Quasar Framework v2.6.0 (Vue 3)
- **Build Tool:** Vite (via @quasar/app-vite)
- **Rich Text Editor:** TipTap v2.1.13
- **State Management:** Pinia v2.0.11
- **Routing:** Vue Router v4
- **HTTP Client:** Axios v1.2.1
- **Styling:** SCSS with PostCSS
- **Code Quality:** ESLint + Prettier

## Project Structure

```
tiptap-ex/
├── .git/                          # Git repository
├── .vscode/                       # VS Code settings
├── public/                        # Static assets
│   └── icons/                     # App icons
├── src/
│   ├── assets/                    # Images, fonts, etc.
│   ├── boot/                      # Quasar boot files
│   │   └── axios.js              # Axios configuration
│   ├── components/               # Reusable Vue components
│   │   ├── tiptap-extensions/   # Custom TipTap extensions
│   │   │   ├── clickable.js     # PP custom node (clickable container)
│   │   │   ├── item.js          # CustomListItem node definition
│   │   │   └── CustomListItemComponent.vue  # Vue component for list items
│   │   └── EssentialLink.vue    # Navigation link component
│   ├── css/                      # Global styles
│   │   ├── app.scss             # Main stylesheet
│   │   └── quasar.variables.scss # Quasar theme variables
│   ├── layouts/                  # App layouts
│   │   └── MainLayout.vue       # Main application layout
│   ├── pages/                    # Route pages
│   │   ├── IndexPage.vue        # Home page
│   │   ├── TipTapBasicPage.vue  # TipTap demo page
│   │   └── ErrorNotFound.vue    # 404 page
│   ├── router/                   # Vue Router configuration
│   │   ├── index.js             # Router setup
│   │   └── routes.js            # Route definitions
│   ├── stores/                   # Pinia stores
│   │   ├── index.js             # Store exports
│   │   ├── example-store.js     # Example store
│   │   └── store-flag.d.ts      # TypeScript definitions
│   └── App.vue                   # Root component
├── index.html                    # HTML entry point
├── package.json                  # Dependencies and scripts
├── quasar.config.js             # Quasar configuration
├── jsconfig.json                # JavaScript/IDE configuration
├── .eslintrc.cjs                # ESLint configuration
├── postcss.config.cjs           # PostCSS configuration
├── .editorconfig                # Editor configuration
└── README.md                    # Project documentation
```

## Key Architectural Decisions

### 1. Path Aliases

The project uses Quasar's path alias system (configured in `jsconfig.json:2-32`):

```javascript
// Instead of relative imports
import Component from '../../components/MyComponent.vue'

// Use aliases
import Component from 'components/MyComponent.vue'
import Page from 'pages/MyPage.vue'
import Layout from 'layouts/MyLayout.vue'
import Store from 'stores/myStore.js'
import Boot from 'boot/myBoot.js'
```

### 2. TipTap Extensions Architecture

The project demonstrates two approaches to custom TipTap nodes:

**a) DOM-based Node View (`clickable.js:5-39`):**
- Custom node named 'pp'
- Uses `addNodeView()` with manual DOM manipulation
- Implements click event handling for non-editable mode
- Uses wrapping input rule: `/^\s*(=)\s$/` to trigger

**b) Vue Component Node View (`item.js:4-33`):**
- Custom node named 'customListItem'
- Uses `VueNodeViewRenderer` with Vue components
- Better integration with Vue ecosystem
- Maintains state via node attributes (e.g., `selected`)

### 3. Router Configuration

Uses hash mode routing (`quasar.config.js:63`):
```javascript
vueRouterMode: 'hash' // URLs will use /#/ prefix
```

Routes are defined in `src/router/routes.js:1-18` with lazy-loaded components.

## Development Workflows

### Initial Setup

```bash
# Install dependencies (supports npm, yarn, or bun)
npm install
# or
yarn
# or
bun install
```

### Development

```bash
# Start dev server with hot-reload (auto-opens browser)
npm run dev
# or
quasar dev
```

The dev server is configured to auto-open the browser (`quasar.config.js:91`).

### Code Quality

```bash
# Run ESLint
npm run lint

# Format code with Prettier
npm run format
```

**ESLint Configuration (`.eslintrc.cjs:1-67`):**
- ECMAScript 2021
- Vue 3 Essential rules
- Prettier integration
- Allows debugger in development
- `prefer-promise-reject-errors` disabled

**Prettier Settings:**
- Formats: `.js`, `.vue`, `.scss`, `.html`, `.md`, `.json`
- Respects `.gitignore`

### Build

```bash
# Production build
npm run build
# or
quasar build
```

Build configuration (`quasar.config.js:57-86`):
- Target browsers: ES2019+, Edge 88+, Firefox 78+, Chrome 87+, Safari 13.1+
- Node target: Node 16+
- Hash routing mode
- Vite-powered builds

## Code Conventions

### Vue Component Style

**Options API (Traditional):**
```vue
<script>
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'ComponentName',
  setup() {
    // Composition API logic
    return { }
  }
})
</script>
```

**Composition API with Script Setup (Preferred for new code):**
```vue
<script setup>
import { ref } from 'vue'

const myRef = ref(null)
</script>
```

See `src/pages/TipTapBasicPage.vue:1-38` for script setup example.

### Import Conventions

1. Always use path aliases (no relative imports)
2. Group imports: Vue/framework first, then libraries, then local files
3. Use lazy loading for routes

### TipTap Editor Setup

Standard pattern for TipTap initialization (`src/pages/TipTapBasicPage.vue:6-14`):

```javascript
import { EditorContent, useEditor } from "@tiptap/vue-3"
import { StarterKit } from "@tiptap/starter-kit"

const editor = useEditor({
  editable: true,
  extensions: [
    StarterKit,
    CustomExtension1,
    CustomExtension2
  ],
  content: '<p>Initial content</p>'
})
```

### Component Naming

- PascalCase for component files: `CustomListItemComponent.vue`
- kebab-case for custom HTML elements: `<custom-list-item>`
- PascalCase for imports and usage: `import CustomListItem from '...'`

## TipTap Extensions Deep Dive

### PP Extension (`src/components/tiptap-extensions/clickable.js`)

**Purpose:** Demonstrates a clickable container node with custom DOM rendering.

**Key Features:**
- Node name: `pp`
- Group: `block`
- Content: `block*` (can contain any block content)
- Input rule: Type `=` followed by space to create
- Click handling: Shows alert when clicked in non-editable mode

**Usage Pattern:**
```javascript
import { PP } from 'components/tiptap-extensions/clickable'

extensions: [PP]
```

### CustomListItem Extension (`src/components/tiptap-extensions/item.js`)

**Purpose:** Custom list item with Vue component integration.

**Key Features:**
- Node name: `customListItem`
- Group: `block`
- Content: `paragraph*` (contains paragraphs)
- Attributes: `selected` (boolean, default: false)
- Renders as: `<custom-list-item>` tag
- Uses VueNodeViewRenderer for Vue component integration

**Component:** `CustomListItemComponent.vue` handles rendering

**Usage Pattern:**
```javascript
import { CustomListItem } from 'components/tiptap-extensions/item'

extensions: [CustomListItem]

// Initial content
content: '<custom-list-item>Item 1</custom-list-item>'
```

## Important Files Reference

### Configuration Files

| File | Purpose | Key Settings |
|------|---------|--------------|
| `quasar.config.js:15-213` | Quasar framework config | Boot files, build target, dev server, plugins |
| `jsconfig.json:1-39` | IDE/compiler config | Path aliases, exclusions |
| `.eslintrc.cjs:1-67` | Linting rules | Vue 3, Prettier, custom rules |
| `postcss.config.cjs` | PostCSS plugins | Autoprefixer, etc. |
| `.editorconfig` | Editor consistency | Indentation, line endings |

### Boot Files

Located in `src/boot/`, these run before the app initializes:
- `axios.js` - Configures Axios for HTTP requests

### Main App Files

- `src/App.vue:1-12` - Root component (simple router-view wrapper)
- `src/router/index.js` - Router initialization with Pinia integration
- `src/router/routes.js:1-18` - Route definitions
- `src/stores/index.js` - Pinia store exports

### Layout System

- `src/layouts/MainLayout.vue:1-121` - Primary layout with:
  - Top toolbar with menu toggle
  - Navigation tabs (TipTap Basic, Home)
  - Left drawer with essential links
  - Quasar version display

## Common Tasks for AI Assistants

### Adding a New TipTap Extension

1. Create extension file in `src/components/tiptap-extensions/`
2. Choose approach:
   - DOM-based: Use `addNodeView()` returning `{ dom, contentDOM }`
   - Vue-based: Use `VueNodeViewRenderer(YourComponent)`
3. Import in page component
4. Add to `extensions` array in `useEditor()`

Example:
```javascript
// src/components/tiptap-extensions/my-extension.js
import { Node } from "@tiptap/vue-3"

export const MyExtension = Node.create({
  name: 'myExtension',
  // ... configuration
})

// In page component
import { MyExtension } from 'components/tiptap-extensions/my-extension'

const editor = useEditor({
  extensions: [StarterKit, MyExtension]
})
```

### Adding a New Route

1. Create page component in `src/pages/`
2. Add route to `src/router/routes.js:1-18`:

```javascript
{
  path: '/',
  component: () => import('layouts/MainLayout.vue'),
  children: [
    { path: 'your-route', component: () => import('pages/YourPage.vue') }
  ]
}
```

3. Optionally add navigation tab in `MainLayout.vue:20-23`:

```vue
<q-route-tab to="your-route" label="Your Label"></q-route-tab>
```

### Adding a New Store

1. Create store file in `src/stores/`
2. Follow Pinia pattern:

```javascript
import { defineStore } from 'pinia'

export const useYourStore = defineStore('yourStore', {
  state: () => ({ }),
  getters: { },
  actions: { }
})
```

3. Import and use in components:

```javascript
import { useYourStore } from 'stores/yourStore'

const store = useYourStore()
```

### Modifying Styles

**Global Styles:**
- Edit `src/css/app.scss` for app-wide styles
- Edit `src/css/quasar.variables.scss` for Quasar theme customization

**Component Styles:**
```vue
<style scoped>
/* Component-specific styles */
</style>

<style>
/* Global styles (use sparingly) */
</style>
```

**TipTap Editor Styles:**
```vue
<style>
.tiptap:focus {
  outline: none;
}
</style>
```

## Quasar Components

This project uses Quasar components extensively. Common ones:

- `q-layout`, `q-page-container`, `q-page` - Layout structure
- `q-header`, `q-toolbar`, `q-drawer` - Navigation
- `q-btn` - Buttons
- `q-card` - Content containers
- `q-route-tab`, `q-tabs` - Tab navigation
- `q-list`, `q-item` - Lists

**Documentation:** https://quasar.dev/vue-components

**Global Quasar Object:**
Access via `$q` in templates or `useQuasar()` in setup:
```javascript
import { useQuasar } from 'quasar'

const $q = useQuasar()
console.log($q.version)
```

## Environment and Dependencies

### Node Version Requirements

As specified in `package.json:36-40`:
- Node: ^18 || ^16 || ^14.19
- npm: >= 6.13.4
- yarn: >= 1.21.1

### Key Dependencies

**Production:**
- `@tiptap/vue-3` (v2.1.13) - TipTap Vue 3 integration
- `@tiptap/starter-kit` (v2.1.13) - TipTap basic extensions
- `@tiptap/extension-paragraph` (v2.1.13) - Paragraph node
- `@tiptap/pm` (v2.1.13) - ProseMirror core
- `quasar` (v2.6.0) - UI framework
- `vue` (v3.x) - Frontend framework
- `vue-router` (v4.x) - Routing
- `pinia` (v2.0.11) - State management
- `axios` (v1.2.1) - HTTP client

**Development:**
- `@quasar/app-vite` (v1.3.0) - Build tooling
- `eslint` (v8.10.0) - Linting
- `prettier` (v2.5.1) - Code formatting
- `autoprefixer` (v10.4.2) - CSS prefixing

## Testing

Currently, no tests are configured (`package.json:11`):
```json
"test": "echo \"No test specified\" && exit 0"
```

**Recommendation:** Consider adding:
- Vitest for unit testing
- Cypress or Playwright for E2E testing
- @testing-library/vue for component testing

## Build Outputs

Build artifacts are generated in `/dist` directory (gitignored).

**Deployment targets available:**
- SPA (Single Page Application) - default
- PWA (Progressive Web App)
- SSR (Server-Side Rendering)
- Mobile (Cordova/Capacitor)
- Desktop (Electron)
- Browser Extension (BEX)

Current configuration is set up for SPA.

## Git Workflow

**Protected/Generated Files (do not modify directly):**
- `bun.lockb` / `package-lock.json` - Lock files
- `.quasar/` - Generated Quasar files
- `dist/` - Build output
- `node_modules/` - Dependencies

**Important:** Always use the lock file matching the package manager being used.

## Platform-Specific Notes

### Multi-Platform Support

Quasar config includes setup for:
- **PWA** (`quasar.config.js:150-161`) - Workbox service worker
- **SSR** (`quasar.config.js:129-147`) - Server-side rendering on port 3000
- **Cordova** (`quasar.config.js:164-166`) - Mobile apps
- **Capacitor** (`quasar.config.js:169-171`) - Mobile apps
- **Electron** (`quasar.config.js:174-201`) - Desktop apps
- **BEX** (`quasar.config.js:204-211`) - Browser extensions

These are configured but not currently active in the build.

## Debugging Tips

### TipTap Editor State

Example from `TipTapBasicPage.vue:16-21`:
```javascript
const handle = () => {
  const { state, view } = editor.value;
  const { $from, to } = state.tr.selection;
  console.log(state.doc.nodeAt($from.pos).childCount);
  console.log($from.node($from.depth).resolve().depth);
}
```

Use `editor.value.state` to inspect:
- `state.doc` - Current document
- `state.selection` - Current selection
- `state.tr` - Transaction builder

### Vue DevTools

Recommended for debugging:
- Vue DevTools browser extension
- Pinia plugin for state inspection
- Component hierarchy inspection

## Best Practices for AI Assistants

### When Adding Features

1. ✅ Use existing path aliases - never use relative imports
2. ✅ Follow the established file structure
3. ✅ Use Quasar components when possible (don't reinvent)
4. ✅ Lazy load route components
5. ✅ Use `<script setup>` for new components
6. ✅ Add proper TypeScript/JSDoc types when possible
7. ✅ Run `npm run lint` and `npm run format` after changes

### When Modifying TipTap Extensions

1. ✅ Understand if you need DOM-based or Vue-based node views
2. ✅ Define proper content models (`content: 'block*'`, etc.)
3. ✅ Add attributes for any stateful properties
4. ✅ Implement parseHTML/renderHTML for serialization
5. ✅ Consider adding input rules for user convenience
6. ✅ Test in both editable and non-editable modes

### When Debugging

1. ✅ Check browser console for errors
2. ✅ Use Vue DevTools to inspect component state
3. ✅ Check TipTap editor state: `editor.value.state.doc`
4. ✅ Verify path aliases are resolving correctly
5. ✅ Check Quasar config for build/dev settings

### Code Quality

1. ✅ All code should pass ESLint
2. ✅ Format with Prettier before committing
3. ✅ Remove console.logs in production code
4. ✅ Add comments for complex TipTap logic
5. ✅ Use semantic component names

## Additional Resources

- **Quasar Docs:** https://quasar.dev
- **TipTap Docs:** https://tiptap.dev
- **Vue 3 Docs:** https://vuejs.org
- **Pinia Docs:** https://pinia.vuejs.org
- **ProseMirror Docs:** https://prosemirror.net (TipTap's foundation)

## Version History

- **Current Version:** 0.0.1
- **Last Updated:** 2025-11-18
- **Author:** voisbe <void.isbe@gmail.com>

---

*This CLAUDE.md file should be updated whenever significant architectural changes are made to the project.*
