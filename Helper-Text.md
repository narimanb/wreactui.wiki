# Import

```js
import { HelperText } from '@narimanb/windmill-react-ui-tailwindcss-3'
```

# Base

You should use `HelperText` to give more information alongside form fields. The default base `HelperText` doesn't need any special prop.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/2d2aca79-7a3e-4c96-aa4c-a002a0b92482)

> Code
```js
<HelperText>Password should have more than 6 characters</HelperText>
```

# Valid

The `valid` prop applies valid styles to the `HelperText`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/8e3910ad-8e5a-4328-8a58-a5c925a685cb)

> Code
```js
<HelperText valid>Your password is strong</HelperText>
```

# Invalid

Give a value of `false` to the `valid` prop to apply invalid styles to the `HelperText`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/8f2db4da-c958-4101-b88b-37da5a67c6cc)

> Code
```js
<HelperText valid={false}>Provide a valid email</HelperText>
```

# Props overview

| Prop | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| `valid` | apply valid or invalid styles to the `input` | `boolean` | |


