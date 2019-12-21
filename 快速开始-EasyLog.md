
0. 创建一个 `webapi` 项目, 引用`EasyLog` (`TODO:` 还没有任何release版), `nuget`中按需引用 `Serilog.Sinks` [https://www.nuget.org/packages?q=serilog.sinks](serilog.sinks)

1. 注入服务

```C#
using EasyLog.WriteLog;

public void ConfigureServices(IServiceCollection services)
{
    ...
    services.AddHttpContextAccessor(); // 可选: 取决于是否需要启用 log trace id 字段
    ...
    services.AddEasyLogger();
    ...
}
```

2. 配置 `Serilog`

```C#
using Serilog;

public void Configure(IApplicationBuilder app)
{
    ...
    app.UseEasyLogger(options =>
    {
        options.App = "SampleWeb";
        // 创建 Serilog.Core.Logger 实例 通常如下所示
        options.Serilog = new LoggerConfiguration().WriteTo.ColoredConsole().CreateLogger();
    });
    ...
}
```

3. 在 `controller` 中写一条日志

```C#
using EasyLog.WriteLog;

public class WeatherForecastController : ControllerBase
{
    private readonly EasyLogger _log;
    public WeatherForecastController(EasyLogger log)
    {
        _log = log;
    }
    public void Get()
        => _log.Information("just information");
}
```

输出的日志(没必**详细**了解这些字段, 这些字段只是在查询中提供**快速定位**功能)

```text
easy_logger(
    "SampleWeb", // 指定的 appid
    "Controllers", // 代码所在的文件夹名
    "WeatherForecastController", // 代码所在的类名
    "Get()", // 生产日志的方法
    "just information", // 日志内容
    null, // 过滤字段1 可在调用手动指定 : _log.Information("just information", filter1: userId);
    null, // 过滤字段2 同上
    "100.0.175.101", // 服务器ip地址(不一定准确)
    "dba0e65b-27f2-483b-b0c5-571b2528b202", // trace id (如在一次请求中记录多条日志, 此值可以将这些日志串联, 形成日志追踪)
    [
        "EasyLog.WriteLog.EasyLogStart.<>c__DisplayClass16_0.<<UseEasyLogHttp>b__2>d.MoveNext()", // 管道
        "EasyLog.WriteLog.EasyLogStart.FormatResponse(HttpResponse response, Func`1 next)",  // 管道 
        "SampleWeb.Controllers.WeatherForecastController.Get()" // 追踪调用 log 的方法
    ] // 方法调用链
)
```
