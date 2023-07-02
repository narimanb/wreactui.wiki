# Import

```js
import { Card, CardBody } from '@narimanb/windmill-react-ui-tailwindcss-3'
```
# Complete example

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/c5c33f78-622a-40f0-aef3-f902f6d4359b)

> Code
```js
<Card>
  <CardBody>
    <p className="mb-4 font-semibold text-gray-600 dark:text-gray-300">Revenue</p>
    <p className="text-gray-600 dark:text-gray-400">
      Lorem ipsum dolor sit, amet consectetur adipisicing elit. Fuga, cum commodi a omnis numquam
      quod? Totam exercitationem quos hic ipsam at qui cum numquam, sed amet ratione! Ratione, nihil
      dolorum.
    </p>
  </CardBody>
</Card>
```

# Card

The `Card` component defines some very basic styles, like background color and borders.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/9d025dba-5dfc-4f56-9592-0c6f808ac9b8)

> Code
```js
<Card>Lorem ipsum dolor sit amet</Card>
```

# Colored

The `Card` component background colors can be overwritten by using the prop `colored` and setting new colors using a `className`.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/1f35611c-5f5a-4a1f-a7bd-0949378efce4)

> Code
```js
<Card colored className="bg-purple-600">
  <CardBody>
    <p className="mb-4 font-semibold text-white">Revenue</p>
    <p className="text-white">
      Lorem ipsum dolor sit, amet consectetur adipisicing elit. Fuga, cum commodi a omnis numquam
      quod? Totam exercitationem quos hic ipsam at qui cum numquam, sed amet ratione! Ratione, nihil
      dolorum.
    </p>
  </CardBody>
</Card>
```

# Card body

The `CardBody` component also define some very basic styles (literally, it's just a `p-4`) and is required for a nice looking card. The benefit of not applying too much styling is that you get a very flexible component.

> Code
```js
<Card className="flex h-48">
  <img className="object-cover w-1/3" src="/img/forest.jpeg" />
  <CardBody>
    <p className="mb-4 font-semibold text-gray-600 dark:text-gray-300">Revenue</p>
    <p className="text-gray-600 dark:text-gray-400">
      Lorem ipsum dolor sit, amet consectetur adipisicing elit. Fuga, cum commodi a omnis numquam
      quod? Totam exercitationem quos hic ipsam at qui cum numquam, sed amet ratione! Ratione, nihil
      dolorum.
    </p>
  </CardBody>
</Card>
```

# Props overview

| Prop | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| `colored` | remove the default background colors | `boolean` | |



