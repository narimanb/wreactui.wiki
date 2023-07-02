This page condensates information about the Windmill component that you may have already seen in Dark theme, Installation and Customization, but gives more details.

# Import

```js
import { Windmill } from '@narimanb/windmill-react-ui-tailwindcss-3'
```

# Base

The default `Windmill` component must encapsulate your root component and it doesn't apply any changes by default.

> This is only recommended if you just want to provide a single light theme.

> Code
```js
// App.js

<Windmill>
  <App />
</Windmill>
```

# Use preferences

The `usePreferences` prop enables these features:

+ Theme toggler to switch between themes.
+ `prefers-color-scheme` support to automatically change to dark theme if user prefers 'dark'
+ `localStorage` storing for user preferences so it's consistent on every visit/load.

All of it taken care with single prop

> Code
```js
// App.js

<Windmill usePreferences>
  <App />
</Windmill>
```

# Dark as default

The `dark` prop turns the dark theme the default.

> Code
```js
// App.js

<Windmill dark>
  <App />
</Windmill>
```

# Custom theme

You can merge a custom theme (that is, you don't need to create a complete theme, just changing little bits is enough) using the `theme` prop.

> Code
```js
// App.js

<Windmill theme={myTheme}>
  <App />
</Windmill>
```

# Props overview

| Prop | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| `usePreferences` | apply user theme preferences and provide utilities | `boolean` | `false` |
| `dark` | define dark theme as default | `boolean` | |
| `theme` | theme to merge with `defaultTheme` | `objcet`| |