# Import

```js
import { Badge } from '@narimanb/windmill-react-ui-tailwindcss-3'
```

# Type

There are five types, applied by the prop `type`: `success`, `danger`, `warning`, `neutral`, and `primary` (default).

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/77dfc8f9-2d6f-436b-babd-4d89b0ba131b)

> Code
```js
<Badge>primary</Badge>
<Badge type="neutral">neutral</Badge>
<Badge type="success">success</Badge>
<Badge type="danger">danger</Badge>
<Badge type="warning">warning</Badge>
```

# Props overview

| Prop | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| `type` | define the color of component | `success`, `primary`, `danger`, `warning`, `neutral` | `primary` |