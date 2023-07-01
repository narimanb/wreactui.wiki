# Import

```js
import { Backdrop } from '@narimanb/windmill-react-ui-tailwindcss-3'
```

# Base

The default base `Backdrop` doesn't expose any prop, but you can still pass it event handlers, etc.

![image](https://github.com/narimanb/windmill-react-ui-tailwindcss-3/assets/37624015/62f61dd6-33c8-4042-b7ff-5c51c64e6f38)

> Code
```js
<Backdrop />
```

# Complete example

This is what a complete example component looks like, with handlers, state, etc.

> Code
```js
import React, { useState } from 'react'
import { Backdrop, Button } from '@narimanb/windmill-react-ui-tailwindcss-3'
function DropdownExample() {
  const [isOpen, setIsOpen] = useState(false)
  function toggleBackdrop() {
    setIsOpen(!isOpen)
  }
  return (
    <div className="relative">
      <Button onClick={toggleBackdrop}>Open backdrop</Button>
      {isOpen && <Backdrop onClick={toggleBackdrop} />}
    </div>
  )
}
export default DropdownExample
```