## Search 搜索组件 API

### search搜索组件

| Properties| Descrition| Type| Default|  
| ----------|---------| ---------| ---------|     
| searchSubmit| 搜索提交回调函数| function| null|

### 使用实例

```
import { Component } from 'react'
import Search from '../../../packages/search'

export default class DemoSearch extends Component {
	constructor(prop) {
		super(prop);

	}

	searchSubmit() {
		console.log('search all');
	}

	render() {

		return(
			<div>
				<Search searchSubmit={this.searchSubmit.bind(this)}></Search>
			</div>
		)
	}
}

```

### 展示

https://eric124120.github.io/fmui-react/#/search