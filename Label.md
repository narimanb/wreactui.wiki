# Import

```js
import { Label } from '@narimanb/windmill-react-ui-tailwindcss-3'
```

# Base

The default base `Label` doesn't need any special prop and should always enclose all elements that it describes.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/31257304-41c3-47b5-b4c7-0b1435008fd7)

> Code
```js
<Label>
  <span>Name</span>
  <Input className="mt-1" />
</Label>
```

# Check/radio

The `check` and `radio` props apply the respective styles to the `input`, making them look beautiful. They are interchangeable, so you could use only `radio` or only `check`, but I would recommend that you use the one that better describes its use.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/fdbdc0e9-2732-4b08-b266-9b3d8a46ebcd)

> Code
```js
<Label radio>
  <Input type="radio" />
  <span className="ml-2">Radio label</span>
</Label>
<Label check>
  <Input type="checkbox" />
  <span className="ml-2">Checkbox label</span>
</Label>
```

# Disabled

The `disabled` prop applies disabled styles to the `label`. You still need to handle the disabled state individually for the inputs. See example below.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/c7246367-73ff-464e-91b7-a164ef4bda85)

> Code
```js
<Label radio disabled>
  <Input type="radio" />
  <span className="ml-2">Disabled radio label</span>
</Label>
<Label check disabled>
  <Input type="checkbox" />
  <span className="ml-2">Disabled checkbox label</span>
</Label>
<Label disabled>
  <span>Name</span>
  <Input className="mt-1" />
</Label>
```

# Props overview

| Prop | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| `check` | apply layout styles to the labels of `checkbox` inputs | `boolean` | |
| `radio` | apply layout styles to the labels of `radio` inputs | `boolean` | |
| `disabled` | apply disabled styles to the `label` | `boolean` | |


