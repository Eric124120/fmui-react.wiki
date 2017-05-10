### Toast API

Support WEB

### Toast 单例模式调用

组件提供了五个静态方法:

```
Toast.success(message, duration, onClose)
Toast.fail(message, duration, onClose)
Toast.normal(message, duration, onClose)
Toast.loading(message, duration, onClose)
Toast.network(message, duration, onClose)
```

参数如下：

| Properties| Descrition| Type| Default|  
| ----------|---------| ---------| ---------|     
| message| 提示内容| string| 操作成功|
| duration| 弹窗时长| number| 3000|
| onClose| 关闭回调函数| function| null|


### 设计思路

![Alt text](https://eric124120.github.io/fmui-react/images/toast.png "设计思路")

### 使用用例
```
import { Component } from 'react'
import Button from '../../../packages/button'
import Toast from '../../../packages/toast'

export default class DemoToast extends Component {
	state = {
		showToast: false,
		toastType: 'success',
		toastTimer: null
	};

	componentWillUnmount () {
		Toast.destroy();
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
			</div>
		)
	}
}
```

### 展示

https://eric124120.github.io/fmui-react/#/toast