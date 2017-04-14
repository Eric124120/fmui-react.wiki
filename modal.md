## Modal API

Support WEB

### Modal

| Properties| Descrition| Type| Default|  
| ----------|---------| ---------| ---------|     
| type| 类型| normal success fail network loading| normal|
| show| 是否显示| bool| false|
| title| 提示标题| string| 提示|
| content| 提示信息| string| 提示信息|
| icon| 图标地址| string| null|
| buttons| Array[{text: "ok", type: 'primary'}]| Array| {text: "ok", type: 'primary'}|


### 单例模式调用
```
Modal.alert({icon: icon, title: title, content: content, buttons: buttons})
```

组件提供了五个静态方法，参数如下：

| Properties| Descrition| Type| Default|  
| ----------|---------| ---------| ---------|     
| icon| 图标地址| string| null|
| title| 提示标题| string| 提示|
| content| 提示信息| string| 提示信息|
| buttons|  Array[{text: "ok", type: 'primary'}]| Array| {text: "ok", type: 'primary'}|

### 使用用例
```
import { Component } from 'react'
import Button from '../../../packages/button'
import Modal from '../../../packages/modal'



const reactIcon = require('./react.png')

export default class DemoDodal extends Component {
	constructor(prop) {
		super(prop);

		this.state = {
			showModal: false
		}
	}

	componentWillUnmount () {
		Modal.destroy();
	}

	alert() {
		const modal = Modal.alert({title: "提示标题", content: "内容提示两行行，内容提示两行行，内容提示两行行", buttons: [
			{
				text: "知道了",
				onClick: function () {
					modal.destroy();
					console.log('知道了');
				}
			}
		]})
	}

	confirm() {
		const modal = Modal.alert({title: "提示标题", content: "内容提示一行，最小高度145", buttons: [
			{
				text: "辅助操作",
				onClick: function () {
					modal.destroy();
					console.log('辅助操作');
				}
			},
			{
				text: "主操作",
				onClick: function () {
					modal.destroy();
					console.log('主操作');
				}
			}
		]})
	}

	iconConfirm() {
		const modal = Modal.alert({icon: reactIcon,title: "提示标题", content: "内容提示一行，最小高度145,内容提示一行，最小高度145", buttons: [
			{
				text: "辅助操作",
				onClick: function () {
					modal.destroy();
					console.log('辅助操作');
				}
			},
			{
				text: "主操作",
				onClick: function () {
					modal.destroy();
					console.log('主操作');
				}
			}
		]})
	}

	render() {
		return(
			<div>
				<div className="fm-flexbox">
					<Button size="large" type="white-orange" onTouchEnd={this.alert}>alert</Button>
				</div>
				<div className="fm-flexbox">
					<Button size="large" type="white-orange" onTouchEnd={this.confirm}>confirm</Button>
				</div>
				<div className="fm-flexbox">
					<Button size="large" type="white-orange" onTouchEnd={this.iconConfirm}>iconConfirm</Button>
				</div>
			</div>
		)
	}

}
```

### 展示链接

https://eric124120.github.io/fmui-react/#/modal