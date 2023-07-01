# Import

```js
import { Alert } from '@narimanb/windmill-react-ui-tailwindcss-3'
```
# Type

There are five types of alerts, applied by the prop type: `success`, `danger`, `warning`, `info` and `neutral` (default).

Every alert comes with an icon that helps identifying the type of alert for colorblind people.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/f265ba1d-cebd-40a0-950f-7134a1d9a00f)

> Code
```js
<Alert>Lorem ipsum dolor sit</Alert>
<Alert type="success">Lorem ipsum dolor sit</Alert>
<Alert type="danger">Lorem ipsum dolor sit</Alert>
<Alert type="warning">Lorem ipsum dolor sit</Alert>
<Alert type="info">Lorem ipsum dolor sit</Alert>
<Alert type="neutral">Lorem ipsum dolor sit</Alert>
```

# onClose

The `onClose` prop is responsible for showing the close button and executing the passed function.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/baccaaf8-b321-4cd7-83cb-8e7c704708bc)

> Code
```js
<Alert type="success" onClose={() => {}}>
  Lorem ipsum
</Alert>
```

# Props overview

| Prop | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| `type` | define the size of component | `success`, `danger`, `warning`, `info`, `neutral` | `neutral` |
| `onClose` | if present, shows a close button and executes a function | function | |
