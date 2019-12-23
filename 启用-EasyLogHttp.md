
启用 `http` 日志之后, 将会按照配置获取 `url`, `method` , `request`(可选), `reponse`(可选)进入日志, 并且提供一系列的过滤方式

## 注意事项

- 使用 `asp.net core` 的 `request pipeline` 拦截请求响应内容, 中间件的注册需要在启用`Mvc`或者`WebApi`之前. 简而言之, 需要在进入`Configure`方法的第一时间, 注册此内容, 如:

```C#
public void Configure(IApplicationBuilder app)
{
    app.UseEasyLogHttp(options =>
    {
        // 配置
    });
    ... // Add.UesMvc() 等内容
}
```

- 因为 `asp` 的一些机制, 捕获这些日志内容必然会有额外的性能消耗.

## 详细配置

1. `LoggingRequest` 配置了需要记录的 request 内容

```C#
app.UseEasyLogHttp(options =>
{
    options.LoggingRequest = new LoggingHttpItem
    {
        IsHasBody = true, // 记录 request body 内容
        HasHeaders = new [] // 记录 request header
        {
            "Content-Type", // 仅记录key比配的的键值对, 其他的值将不会进入日志(优化日志体积)
            "User-Agent"
        },
        IsHasCookies = true // cookies 内容
    },
    options.LoggingResponse = ...,
    options.Filter1 = ...,
    options.Filter2 = ...,
});
```

2. `LoggingResponse` 配置同上.

3. `Filter1` 配置将从请求或者响应的什么字段中如何获取 `filter1` .  
注: `filter1` 是一个日志字段, 用来定位日志.  
比如: 这个字段存入当前登录用户id, 那么在搜索日志的时候. 限制这个字段为用户id, 查出来的就全部是这个用户调用接口的日志.  
存在 `FilterGetWayByDictionary`, `FilterGetWayByString` 两种形式,这边都会演示一下

> FilterGetWayByDictionary

```C#
app.UseEasyLogHttp(options =>
{
    options.Filter1 = new FilterGetWayByDictionary // 从字典的类型中筛选出 filter 字段
    {
        FilterWay = FilterGetWayByDictionaryEnum.RequestHeaders // filter 存在于请求头中
        GetFilterFunc = header =>
        {
            return headers["user-id"]; // 从 request header 中获取 user-id 的值, 存入 filter1.
        }
    };
});
```

不过上面的代码有个问题, `IDictionary` 在不能索引到 `user-id` 的时候, 会抛出 `KeyNotFoundException` 异常, 虽然我会在底层捕获异常, 不至于中断代码, 但是依然建议使用安全操作.

```C#
GetFilterFunc = header =>
{
    if (headers.TryGetValue("user-id", out var v1)) // 寻找 header 中的 user-id
        return v1;
    if (headers.TryGetValue("token", out var v2)) // 如果没有, 再尝试获取 token 作为过滤字段
        return v2;
    return null; // 如果都没有返回 null
}
```

> FilterGetWayByString

```C#
app.UseEasyLogHttp(options =>
{
    options.Filter1 = new FilterGetWayByString // 从字符串中截取出 filter 字段
    {
        FilterWay = FilterGetWayByStringEnum.Url, // filter 字段存在于 url 中
        GetFilterFunc = url =>
        {
            var @parmas = HttpUtility.ParseQueryString(new Uri(url).Query);
            var v1 = @parmas.Get("id"); // 获取url中的id参数
            if(!string.IsNullOrWhiteSpace(v1))
                return v1;
            var v2 = @parmas.Get("name"); // 如果没有, 再尝试获取url中的 name参数
                return v2;
        }
    }
});
```

4. 关于 `FilterGetWayByDictionary`, `FilterGetWayByString` 的适用场景  

首先, 一个健康的 `web` 项目, 必然会存在数量较大的 `http` 请求. 如果在请求响应的结果数据并非期待数据的时候, 因为短时间内有大量的请求被记录, 往往不能快速的定位. 那么记录请求将变的毫无意义. 所以衍生出 `Filter1`, `Filter2` 帮助定位日志. 而很多时候, 请求的 `url`, `body` 可能千奇百怪. 配置的规则不能捕获到想要的过滤值, 那么就要求在编写代码, 设计 `api` 能遵循统一的规范.  
比如: 在 `header` 必须包含请求的唯一`id`, 并将这个id记录在过滤字段中, 且通过响应返回到客户端. 通过这样的设置, 可以在发生异常的时候, 通过客户提供的唯一`id`, 快速捕获到客户在发送请求的全部参数.
