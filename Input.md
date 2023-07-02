# Input

```js
import { Input } from '@narimanb/windmill-react-ui-tailwindcss-3'
```

# Base

The default base `input` doesn't need any special prop, but all attributes that you would usually use in normal HTML are available here too. Note that if you're not using a `Label` component (not recommended), you should use an `aria-label` attribute to give screen readers a label.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/c9032d1b-f442-49b8-aad9-f272244eb0d6)

> Code
```js
<Input />
<Input aria-label="Bad" placeholder="Prefer a Label" />
<Label>
  <span>Better to use a label</span>
  <Input className="mt-1" />
</Label>
```

# Disabled

The `disabled` prop applies disabled styles to the `input`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/d893f600-1a89-4c22-a2ec-fff56d33daf8)

> Code
```js
<Input disabled />
```

# Valid

The `valid` prop applies valid styles to the `input`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/f9d6cccd-da1c-4362-909f-2e7d076c378f)

> Code
```js
<Input valid />
```

# Invalid

Give a value of `false` to the `valid` prop to apply invalid styles to the `input`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/5c70c6f1-e62a-4178-bba9-c78d5621f22d)

> Code
```js
<Input valid={false} />
```

# Helper text

Use `HelperText` to give more information about the related `input`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/b034ff09-a79b-41a9-9a0c-24ec7291b18e)

> Code
```js
<Label>
  <Input type="text" />
  <HelperText>Password should have more than 6 characters</HelperText>
</Label>
<Label>
  <Input type="text" valid />
  <HelperText valid>Your password is strong</HelperText>
</Label>
<Label>
  <Input type="text" valid={false} />
  <HelperText valid={false}>Provide a valid email</HelperText>
</Label>
```

# Radio

Use `radio` as the value of `type` attribute to create a `radio` styled `input`. Note that you need to provide an `onChange` event handler for `checked` elements. If you don't, they will render a read-only field.

See `Label` for more on its usage with radios. *`div` used just for the example.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/87a7bc85-483b-43fd-9f3e-f7f581d95a54)

> Code
```js
<Input type="radio" />
<Input type="radio" checked />
<div>
<Label radio>
  <Input type="radio" />
  <span className="ml-2">Go to Label to read more</span>
</Label>
</div>
```

# Checkbox

Use `checkbox` as the value of `type` attribute to create a `checkbox` styled `input`. Note that you need to provide an `onChange` event handler for `checked` elements. If you don't, they will render a read-only field.

See `Label` for more on its usage with checkboxes. *`div` used just for the example.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/30e2ab5c-1316-4aaa-8799-2ec81e9d55ee)

> Code
```js
<Input type="checkbox" />
<Input type="checkbox" checked />
<div>
<Label check>
  <Input type="checkbox" />
  <span className="ml-2">Go to Label to read more</span>
</Label>
</div>
```

# Props overview

| Prop | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| `type` | define the type of the `input`. See `Textarea` for textareas. | `string` | `text` |
| `disabled` | apply disabled styles to the `input` | `boolean` | |
| `valid` | apply valid or invalid styles to the `input` | `boolean` | |


