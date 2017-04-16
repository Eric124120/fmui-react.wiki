## Flex API

Support WEB

### Flex

flexbox容器


### FlexItem

flexbox子项


### 使用实例

```
import { Component } from 'react'
import { Flex, FlexItem } from '../../../packages/flex'


export default class DemoFlex extends Component {
	constructor(prop){
		super(prop)
	}

	render() {

		return(
			<Flex>
				<FlexItem>
					<div>1</div>
				</FlexItem>
				<FlexItem>
					<div>2</div>
				</FlexItem>
			</Flex>
		)
	}
}

```

### 展示

https://eric124120.github.io/fmui-react/#/flex