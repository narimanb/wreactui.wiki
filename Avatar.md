# Import

```js
import { Avatar } from '@narimanb/windmill-react-ui-tailwindcss-3'
```
# Size

There are three sizes, applied by the prop size: `large`, `regular` (default) and `small`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/4da34f66-c28e-4869-a298-2a51a4e8d830)

> Code
```js
<Avatar size="large" src="/img/avatar-1.jpg" alt="Judith" />
<Avatar src="/img/avatar-1.jpg" alt="Judith" />
<Avatar size="small" src="/img/avatar-1.jpg" alt="Judith" />
```
# Image

Pass an image to the avatar using the prop `src`.

> Code
```js
<Avatar src="/img/avatar-1.jpg" alt="Judith" />
```

# Alternate text

Pass an alternate text to the avatar using the prop `alt`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/82647448-ebef-427f-97c8-893fa81facd3)

> Code
```js
<Avatar src="/img/avatar-2.jpg" alt="George" />
```

# Props overview

| Prop | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| `size` | define the size of component | `large`, `regular`, `small` | `regular` |
| `src` | `required` define the source of the image | `string` | |
| `alt` | `required` alternate text of the image | `string` | |
