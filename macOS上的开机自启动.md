# macOS上的开机自启动

## 用来干啥？

这份 Wiki 主要说明如何通过 macOS 上的 Daemon 管理程序[`launchctl`](https://en.wikipedia.org/wiki/Launchd)（类似于 Linux 系统中的`systemctl`）来运行`cqu-de`。可以满足**后台静默运行**和**开机自启动**的需求。

## 怎么干？

### 1. 配置 [Property List](https://en.wikipedia.org/wiki/Property_list) 文件

Property List 文件中提供了 launchctl 需要知道的有关 cqu-de 的信息。

下面提供了一个供 cqu-de 使用的模版，使用前需要将 `path/to/cqu-de/executable` 改成 cqu-de 可执行文件的路径（可以在终端使用`which cqu-de`查询）。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Disabled</key>
    <false/>
    <key>KeepAlive</key>
    <false/>
    <key>RunAtLoad</key>
    <true/>
    <key>Label</key>
    <string>cqu-de</string>
    <key>ProgramArguments</key>
    <array>
        <string>path/to/cqu-de/executable</string>
    </array>
</dict>
</plist> 
```

修改完之后，将文件保存到当前用户目录下的 `Library/LaunchAgents` 目录中 （`Library`文件夹默认隐藏，可以使用`command⌘+shift⇧+.`显示隐藏文件夹）。文件名可以取为 `com.cqu-ai.cqu-de.plist`。

### 2. 注册并运行

- 打开终端，切换到`LaunchAgents`目录。

`cd $HOME/Library/LaunhAgents`

- 注册服务

`launchctl load com.cqu-ai.cqu-de.plist`

- 运行服务

`launchctl start cqu-de`

- 验证`drcom`是否运行

`losf -i:61440`

如果出现了一个`python`进程则说明可能成功。

至此，配置已经全部进行完毕，可以自行进行自启验证。

如果需要暂时停止`cqu-de`可以使用`launchctl stop cqu-de`命令。需要开启时再使用`launchctl start cqu-de`开启。

3. 取消服务

如果你不想用了，可以通过以下操作取消服务：

- 打开终端，切换到`LaunchAgents`目录。

`cd $HOME/Library/LaunhAgents`

- 停止运行

`launchctl stop cqu-de`

- 撤销服务

`launchctl unload com.cqu-ai.cqu-de.plist`

最后，你也可以选择删掉`com.cqu-ai.cqu-de.plist`这个文件。