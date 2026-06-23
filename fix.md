# InstrunetBackend 项目问题汇总

## 严重（编译/运行时错误）

### 1. RemoteProcessor 缺少 LangVersion>preview
- **文件:** `InstrunetRemoteProcessor/InstrunetRemoteProcessor.csproj`
- **问题:** `Program.cs:176-184` 使用了 `extension` 关键字（C# 13 预览特性），但 csproj 中没有 `<LangVersion>preview</LangVersion>`，会导致编译错误。
- **修复:** 在 csproj 中添加 `<LangVersion>preview</LangVersion>`。

### 2. 嵌入资源名称不匹配（unlock_music vs unlock-music）
- **文件:** `InstrunetBackend.Server/Program.cs:169`、`InstrunetBackend.Server/lib/LibraryHelper.cs:159`
- **问题:** 资源名称使用下划线（`unlock_music`），但实际目录使用连字符（`unlock-music`）。`GetManifestResourceStream()` 返回 null，NCM 音乐解密功能静默失败。
- **修复:** 将两处资源名称字符串中的 `unlock_music` 改为 `unlock-music`。

### 3. net10.0 尚未正式发布
- **文件:** `InstrunetBackend.Server.csproj`、`InstrunetRemoteProcessor.csproj`、`InstrunetTestProject.csproj`
- **问题:** 项目目标框架为 `net10.0`，需要预览版 .NET SDK。没有 `global.json` 锁定 SDK 版本。
- **修复:** 降级到 `net9.0`，或添加 `global.json` 锁定所需的预览版 SDK 版本。

### 4. RemoteProcessor 中 DbContext 引用了不存在的嵌入资源
- **文件:** `InstrunetRemoteProcessor/Context/InstrunetDbContext.cs:35`
- **问题:** 引用了 `"InstrunetBackend.Server.InstrunetDbSecret"`，该资源仅在 Server 项目中嵌入。如果使用该 DbContext 会抛出 NullReferenceException。
- **修复:** 删除 RemoteProcessor 中无用的 DbContext 和模型文件，或将资源也嵌入该项目。

## 高优先级

### 5. CleanupHandler 属性存在死锁风险
- **文件:** `InstrunetBackend.Server/Program.cs:29-37`
- **问题:** 属性 getter 中 `while (field is null)` 循环阻塞。如果 `CleanupHandler` 从未被设置，线程将永久死锁。
- **修复:** 改为可空属性，调用处使用 `?.Invoke()`，或采用合适的异步模式。

### 6. 使用不稳定的 RC 版 NuGet 包
- **文件:** `InstrunetRemoteProcessor/InstrunetRemoteProcessor.csproj:10`
- **问题:** `Microsoft.AspNetCore.OpenApi` 版本 `10.0.0-rc.1.25451.107` 是候选发布版，不稳定。
- **修复:** 降级到最新稳定版。

### 7. 项目间目标框架不一致
- **文件:** 所有 `.csproj` 文件
- **问题:** `FrontEndDeployer` 目标为 `net9.0`，其余 3 个项目为 `net10.0`。混合 TFM 可能导致兼容性问题。
- **修复:** 将所有项目统一为相同的目标框架。

### 8. 发布配置文件路径过期
- **文件:** `InstrunetBackend.Server/Properties/PublishProfiles/FolderProfile.pubxml`、`InstrunetBackend.FrontEndDeployer/Properties/PublishProfiles/FolderProfile.pubxml`
- **问题:** PublishUrl 引用 `net9.0`，但项目现在是 `net10.0`。
- **修复:** 更新路径以匹配当前目标框架。

## 中优先级

### 9. 大量模型代码重复
- **文件:** `InstrunetBackend.Server` 和 `InstrunetRemoteProcessor` 中约 20 个模型文件
- **问题:** 相同命名空间下的模型在两个项目中重复定义，维护困难。
- **修复:** 将共享模型提取到独立的类库项目中。

### 10. RemoteProcessor 中的死代码
- **文件:** `InstrunetRemoteProcessor/Context/`、`InstrunetModels/`、部分 `IndependantModels/`
- **问题:** DbContext 和模型文件从未被 `Program.cs` 引用，完全是死代码。
- **修复:** 删除无用文件或创建共享库。

### 11. 同步阻塞异步调用
- **文件:** `InstrunetBackend.Server/Endpoints/MapJustTalkEndpoints.cs:26`、`InstrunetBackend.Server/Program.cs:65-73`
- **问题:** `GetAwaiter().GetResult()` 同步阻塞线程，高并发下可能导致线程池饥饿。
- **修复:** 正确使用 async/await，或在可用时使用同步 API。

### 12. 硬编码 URL
- **文件:** `InstrunetBackend.Server/Program.cs:56`（`localhost:8201`）、`InstrunetBackend.Server/Endpoints/MapProcessingEndpoints.cs:338`（`localhost:3958`）
- **问题:** URL 硬编码，未从配置中读取。
- **修复:** 移至 `appsettings.json` / `IConfiguration`。

### 13. 外部可执行文件依赖未记录
- **文件:** `InstrunetRemoteProcessor/Program.cs:40,118`
- **问题:** 依赖系统 PATH 中的 `audio-separator`，无文档或安装脚本。
- **修复:** 记录依赖关系或将工具打包。

### 14. Process 对象未统一释放
- **文件:** `InstrunetRemoteProcessor/Program.cs:48-73`
- **问题:** 部分代码路径未释放 `Process` 对象。
- **修复:** 对所有 `Process` 实例使用 `using` 语句。

### 15. NuGet 包版本使用通配符
- **文件:** `InstrunetBackend.Server.csproj:20`
- **问题:** `Microsoft.EntityFrameworkCore.Sqlite` 版本为 `9`（通配符），不确定性强。
- **修复:** 锁定到具体版本号。

## 低优先级

### 16. 未解决的 TODO
- **文件:** `InstrunetBackend.Server/lib/LibraryHelper.cs:156`
- **问题:** `// TODO Environment dependant code` 注释表示未完成的工作。

### 17. 缺少 Docker 支持
- **问题:** 解决方案中没有 `Dockerfile` 或 `docker-compose.yml`。

### 18. HTTPS 未配置
- **文件:** `InstrunetBackend.Server/Program.cs:283-286`
- **问题:** HTTPS 重定向被注释掉，证书文件存在但未使用。
