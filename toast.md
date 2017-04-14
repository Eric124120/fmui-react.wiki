### Toast API

Support WEB

### Toast

| Properties| Descrition| Type| Default|  
| ----------|---------| ---------| ---------|     
| type| 类型| normal success fail network loading| normal|
| show| 是否显示| bool| false|
| message| 提示信息| string| 成功|
| modal| 是否显示遮罩| bool| true|
| duration| 弹窗时长| number| 3000|
| autoClose| 是否自动关闭| bool| true|
| onClose| 关闭回调函数| function| null|


### 单例模式调用
```
Toast.success(message, duration, onClose)
Toast.fail(content, duration, onClose)
Toast.normal(content, duration, onClose)
Toast.loading(content, duration, onClose)
Toast.network(content, duration, onClose)
```

组件提供了五个静态方法，参数如下：

| Properties| Descrition| Type| Default|  
| ----------|---------| ---------| ---------|     
| message| 提示内容| string| 操作成功|
| duration| 弹窗时长| number| 3000|
| onClose| 关闭回调函数| function| null|

### 使用用例
```
import { Component } from 'react'
import Button from '../../../packages/button'
import Toast from '../../../packages/toast'

export default class DemoToast extends Component {
	state = {
		testShow: false,
		showToast: false,
		toastType: 'success',
		toastTimer: null
	};

	componentWillUnmount () {
		Toast.destroy();
	}

	onClick() {
		this.setState({testShow: true})
	}

	handler(type) {
		/*var t = Toast.show({
			show: true,
			type: type,
			autoClose: type != 'loadding',
			message: type,
			onClose: function () {
				console.log('函数回调', type);
			}
		});*/

		const toastMap = {
			"normal": "这是一个通用的提示",
			"success": "操作成功",
			"fail": "操作失败",
			"network": "网络异常",
			"loading": "加载中...",
		}


		var t = Toast[type](toastMap[type], 2000, () => {console.log('函数回调', type)})


		if(type == 'loading')
			setTimeout(function () {
				t.destroy();
			},3000);

	};

	render() {
		return(
			<div>
				<div className="fm-flexbox">
					<Button size="large" type="white-orange" onTouchEnd={this.handler.bind(this, 'normal')}>normal</Button>
				</div>
				<div className="fm-flexbox">
					<Button size="large" type="white-orange" onTouchEnd={this.handler.bind(this, 'success')}>toast-success</Button>
				</div>
				<div className="fm-flexbox">
					<Button size="large" type="white-orange" onTouchEnd={this.handler.bind(this, 'fail')}>toast-fail</Button>
				</div>
				<div className="fm-flexbox">
					<Button size="large" type="white-orange" onTouchEnd={this.handler.bind(this, 'network')}>toast-network</Button>
				</div>
				<div className="fm-flexbox">
					<Button size="large" type="orange-white" onTouchEnd={this.handler.bind(this, 'loading')}>toast-loading</Button>
				</div>

				<div className="fm-flexbox">
					<Button size="large" type="orange-white" onClick={this.onClick.bind(this)}>Toast（非单例模式）</Button>
				</div>
				<Toast show={this.state.testShow}/>
			</div>
		)
	}
}
```