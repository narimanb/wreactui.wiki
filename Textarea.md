# Import

```js
import { Textarea } from '@narimanb/windmill-react-ui-tailwindcss-3'
```

# Base

The default base `textarea` doesn't need any special prop, but all attributes that you would usually use in normal HTML are available here too. Note that if you're not using a `Label` component (not recommended), you should use an `aria-label` attribute to give screen readers a label.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/23749b01-6e97-4e30-8c37-1e4818a7a424)

> Code
```js
<Label>
  <span>Message</span>
  <Textarea className="mt-1" rows="3" placeholder="Enter some long form content." />
</Label>
```

# Disabled

The `disabled` prop applies disabled styles to the `textarea`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/2e6cc49b-8533-49fb-b18f-b1c6f95ab8a1)

> Code
```js
<Textarea disabled rows="3" placeholder="Enter some long form content." />
```

# Valid

The `valid` prop applies valid styles to the `textarea`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/84e587a1-9177-4fb6-b471-bcdec275222d)

> Code
```js
<Textarea valid rows="3" placeholder="Enter some long form content." />
```

# Invalid

Give a value of `false` to the `valid` prop to apply invalid styles to the `textarea`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/15600802-d1a9-4d66-933b-93bed1dcd254)

> Code
```js
<Textarea valid={false} rows="3" placeholder="Enter some long form content." />
```

# Props overview

| Prop | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| `disabled` | apply disabled styles to the `textarea` | `boolean` | |
| `valid` | apply valid or invalid styles to the `textarea` | `boolean` | |





