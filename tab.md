## Tab 组件 API

### Tab组件

| Properties| Descrition| Type| Default|  
| ----------|---------| ---------| ---------|
| currentIndex| 设置默认选择索引（从0开始）| number| 0|
| type| 展示类型| String['normal','bottom']| 'normal'|
| searchHandle| 搜索框节点| node| null|
| onSelect| 选择tab回调函数| function| null|


### 使用实例

```
import { Component } from 'react'
import Tab from '../../../packages/tab'
import './tab.scss'

export default class DemoFlex extends Component {
	constructor(prop){
		super(prop)

	}

	render() {

		return(
				<Tab>
					<div type="content" name="tab一">
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
						<div className="list-item">内容一</div>
					</div>
					<div type="content" name="tab二">
						<div className="list-item">内容二</div>
					</div>
					<div type="content" name="tab三">
						<div className="list-item">内容三</div>
					</div>
				</Tab>
		)
	}
}
```

### 展示

https://eric124120.github.io/fmui-react/#/tab