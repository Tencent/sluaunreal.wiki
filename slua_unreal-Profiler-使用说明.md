# slua_unreal Profiler 使用说明
slua_unreal 中提供了一个性能分析工具 slua profiler, 包括真机的性能分析。通过一个简单的说明来告诉大家如何使用slua profiler。
## 工程参数配置
在大家完成sluaunreal的配置可以正常使用后，如果需要开启 profiler，首先需要修改目标工程的xxx.Build.cs文件（参考democpp.Build.cs，如下），和sluaunreal的工程配置文件相比，需要在依赖库和搜索路径中加入slua_profile 模块

```C++
PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
	
PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "Http" });

PrivateDependencyModuleNames.AddRange(new string[] { "slua_unreal", "slua_profile", "Slate", "SlateCore", "UMG", "Http" });

PrivateIncludePathModuleNames.AddRange(new string[] { "slua_unreal" });
PublicIncludePathModuleNames.AddRange(new string[] { "slua_unreal","slua_profile" });
```

## 在Lua中开启slua_profiler
在完成工程参数配置后，就是需要在代码中调用slua_profilerd的start()方法来开启profiler了

```Lua
start(host, port)
```
* host: 是大家需要传递的目标IP地址, 在 demopp 中，host默认是回环地址（127.0.0.1）。因此如果在真机上调试时，profiler是无法接收到socket发送的数据的，需要更改host。
* port: 是目标IP地址监听的端口信息, 在 demopp 中，监听端口默认是8081。如果更改监听端口，需要将Plugins文件夹下的"slua_unreal/Source/slua_profile/Privite/slua_remote_profile.cpp"文件中的Server端监听端口更改至start()中填入端口号

#### 调用start()方法代码示例

```Lua
-- 判断是否有成功引入slua_profiler模块
if slua_profiler then
	-- 根据实际的情况填入对应的 host 和 port
	slua_profiler.start("127.0.0.1", 8081)
end
```
## 使用Profiler查看具体性能
在以上所有配置都完成后，此时编译运行大家的UE，可以在UE顶部的工具栏中选择“窗口” -> “slua Profile” 来开启profiler。

具体操作如下图所示
![open_profiler_toolbar](https://user-images.githubusercontent.com/22981317/68653007-b1243f80-0565-11ea-80a9-f1df3e7de129.png)
开启后具体界面如图
![profiler_open](https://user-images.githubusercontent.com/22981317/68653066-d1ec9500-0565-11ea-8d37-c746178332d8.png)

### 非真机调试
在使用非真机调试时，start()方法传入的host默认设置为回环地址(127.0.0.1), 端口设置参考上部分start()方法中prot参数的填入。然后按照上面的方式打开Profiler便可以收到CPU和memory数据。

### 真机调试
如果大家需要在手机端进行性能分析，由于slua_profiler使用的socket进行数据的传输，所以大家首先要保证Server端和真机端在同一个局域网下，并且可以进行数据的传输。然后大家配置好需要打包平台的一些参数，需要将Lua代码在打包时加入，但是并不作为apk的一部分。
具体操作如图：

* 首先大家要在项目设置中选择“打包”->"Packaging"
![find_package_copy](https://user-images.githubusercontent.com/22981317/68653096-e9c41900-0565-11ea-984d-5b8bc8a756be.png)

* 然后选择"Additional Non-Asset Directories To Copy"->选择自己的Lua代码所在的文件夹并加入。
![Dir_copy_insert](https://user-images.githubusercontent.com/22981317/68653184-1e37d500-0566-11ea-994c-65b8a854ebda.png)

等待打包完成后，打开自己的app，再打开slua Profiler便可以收集到性能信息了。
![remote_profiler](https://user-images.githubusercontent.com/22981317/68653231-3d366700-0566-11ea-92c6-a924cbd346a0.png)

## Profiler 功能介绍
#### CPU 
* 只需要点击图表需要查看的点，便可以查看CPU 图表上任意一点的数据，在图表下方有该采样点的具体数据
* 点击顶部的Clear按钮，可以将历史数据清除，包括已经显示在界面上的数据
* 取消勾选顶部的Animate按钮时，会停止图表的滚动，并且数据收集也会暂停，重新勾选后将会继续记录数据
![CPU_show](https://user-images.githubusercontent.com/22981317/68653288-5ccd8f80-0566-11ea-9d61-0468952d7296.png)

### Memory
* 点击顶部的Clear按钮，可以将历史数据清除，包括已经显示在界面上的数据
* 取消勾选顶部的Animate按钮时，会停止图表的滚动，并且数据收集也会暂停，重新勾选后将会继续记录数据
* 可以在图表上选中任意一段有效区域，在图表下面的详细数据中，会对比这一段区域中起始两点的内存变化，绿色表示内存减少，红色表示内存增加，白色表示内存没有改变。起始点内存数据的变化的结果，会在输出日志中打印。

![mem_choose_part](https://user-images.githubusercontent.com/22981317/68652906-80440a80-0565-11ea-82f2-e310218f5af2.png)
 
![mem_diff_log](https://user-images.githubusercontent.com/22981317/68653336-7d95e500-0566-11ea-9215-3d3f97206444.png)

* Forced GC 按钮可以对Lua的内存进行强制GC，GC后内存的变化会打印在日志中(如果使用真机则会打印在真机的日志中)，也可以通过此功能检查Lua是否存在内存泄漏情况
	* 真机测试 Forced GC后 
![mem_remote_GC_log](https://user-images.githubusercontent.com/22981317/68653377-943c3c00-0566-11ea-8716-4593c9f03ce5.png)

	* 非真机测试 Forced GC后
	
		![mem_GC_log](https://user-images.githubusercontent.com/22981317/68653417-a8803900-0566-11ea-8a54-2341796c91b6.png)
		
## Profiler问题排查方法
如果遇到Profiler打开后但是未能接收到数据时，常见的排查问题所在的方法

* 检查端口和host是否有设置正确，尤其是真机调试时，打包后存放Lua代码文件夹中的start方法填入的host和端口是否正确。
* 检查是否连在同一局域网下，如果确认连接在同一局域网下，检查能否传输数据。比如，当我同时连在我自己的iPhone热点的时候，数据便出现了传送失败的情况，但是连在他人热点或者公司局域网时，数据时可以正常接收。
* 更方便的是在源码中在数据接收和发送后加入Log，定位是发送失败还是接收失败。
