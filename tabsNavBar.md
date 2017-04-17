## TabsNavBar 组件 API

### TabsNavBar 父组件

| Properties| Descrition| Type| Default|  
| ----------|---------| ---------| ---------|
| currentIndex| 设置默认选择索引（从0开始）| number| 0|
| onSelect| 选择tab回调函数| function| null|

### TabsNavItem 子组件


### 使用实例

```
import { Component, PropTypes } from 'react';
import {TabsNavBar, TabsNavItem} from '../../../packages/tabsNavBar'

export default class DemoTabsNavBar extends Component {
	constructor(prop) {
		super(prop);

		this.state = {
			currentIndex: 0
		}

	}

	selectAction(selectIndex) {
		this.setState({
			currentIndex: selectIndex
		});
	}


	render() {

		return (
			<div>
				<TabsNavBar currentIndex={ this.state.currentIndex }
				            onSelect={(selectIndex) => this.selectAction(selectIndex)}>
					<TabsNavItem>选项一</TabsNavItem>
					<TabsNavItem>选项二</TabsNavItem>
					<TabsNavItem>选项三</TabsNavItem>
				</TabsNavBar>
				<div>
					{`选项${this.state.currentIndex}的内容`}
				</div>
			</div>
		);
	}
}
```

### 展示

https://eric124120.github.io/fmui-react/#/tabsNavBar