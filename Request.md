*下面提到的约定是一个实验性的尝试，欢迎讨论完善...*

# 是什么
一个封装了[fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)的模块。
平时请求都走$.ajax封装的库，而ajax用的底层XHR。fetch就是想取代XHR，同时减低对jquery的依赖，何乐不为。
[国内有介绍](http://segmentfault.com/a/1190000003810652)

# 怎么用

```js
// get
// 返回原生Promise https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
// 成功的数据是原封不动的数据
Request('url').data({id:1}).get();  

// post
// 返回原生Promise
Request('url').data({id:1}).post(); 
```

get的数据会以url参数形式体现。
post的数据会以表单形式体现。

然而还有post传json字符串的场景，只需data换成json即可
```js
// post json
Request('url').json({id:1}).post();
```

# 约定
- 返回是json数据
- 返回格式是 
```js
{
code: 0, // 返回码
data: {}, // 任何业务数据数据 {}   []  string  number 等
msg: 'error' // 业务失败的消息
}
```
- code等0代表成功。其他代表失败。有些场景code:1代表成功，只需调用code([1])设置。 不过不建议这样处理，最好在data中体现吧。
- 成功只关心data，失败只关心msg


# end
