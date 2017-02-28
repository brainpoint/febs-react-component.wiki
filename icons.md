# Example
***

```js
'use strict';
import React, { Component } from 'react';
import { AppRegistry, StyleSheet, } from 'react-native';
import { Icons } from 'react-componet'

class app extends Component {
  render() {
    return (Icons.getIconArrowLeft());
  }
}
```

# Icons.
***

提供如下图标供系统使用; 以下方法返回一个Image元素

- Icons.getIconArrowLeft(style=null)
- Icons.getIconCross(style=null)
- Icons.getIconMinArrowRight(style=null)
- Icons.getIconMinArrowDown(style=null)
- Icons.getIconMinArrowLeft(style=null)
- Icons.getIconClose(style=null)
- Icons.getIconCloseCircle(style=null)
- Icons.getIconSearch(style=null)
