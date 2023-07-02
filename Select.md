# Import

```js
import { Select } from '@narimanb/windmill-react-ui-tailwindcss-3'
```

# Base

The default base `select` doesn't need any special prop, but all attributes that you would usually use in normal HTML are available here too. Note that if you're not using a `Label` component (not recommended), you should use an aria-label attribute to give screen readers a label.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/2dd89295-d9b7-4a3a-8e24-e22c9a49a455)

> Code
```js
<Label>
  <span>Requested Limit</span>
  <Select className="mt-1">
    <option>$1,000</option>
    <option>$5,000</option>
  </Select>
</Label>
```

# Multiple

A multi `select` is created including the `multiple` prop to the Select.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/915e6ce6-c7cc-4c99-bceb-9f7e62f88b9b)

> Code
```js
<Label>
  <span>Multiselect</span>
  <Select className="mt-1" multiple>
    <option>Option 1</option>
    <option>Option 2</option>
    <option>Option 3</option>
    <option>Option 4</option>
    <option>Option 5</option>
  </Select>
</Label>
```

# Disabled

The `disabled` prop applies disabled styles to the `select`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/277fbc70-ec6f-4bba-b3b8-e4552b8e06ac)

# Valid

The `valid` prop applies valid styles to the `select`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/f73137ba-a9d5-49c8-a1a5-2c9fffed28f3)

> Code
```js
<Select valid>
  <option>$1,000</option>
  <option>$5,000</option>
</Select>
```

# Invalid

Give a value of `false` to the valid prop to apply invalid styles to the `select`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/f49334ae-e107-46c0-af72-84ef989a1054)

> Code
```js
<Select valid={false}>
  <option>$1,000</option>
  <option>$5,000</option>
</Select>
```

# Props overview

| Prop | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| `disabled` | apply disabled styles to the `select` | `boolean` | |
| `valid` | apply valid or invalid styles to the `select` | `boolean` | |
| `multiple` | create a multi option `select` | `boolean` | |



