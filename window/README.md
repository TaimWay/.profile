# Windows 验证（候选 1 / 3 / 5）

## 前置条件

- Windows 10/11
- Rust 工具链（stable 即可，需 edition 2024 支持）
- JDK 21，已设置环境变量 JAVA_HOME（指向 JDK 根目录，例如 C:\Program Files\Eclipse Adoptium\jdk-21...）
- Git、javac 在 PATH 中
- 可访问 GitHub 与 crates.io（脚本会 clone 仓库并下载依赖）

## 运行

在 PowerShell 中：

    cd varch\window
    .\verify.ps1

脚本会：
1. clone java-manager 到 varch\window\repo，并 checkout 79a45b35139313591bdf70ca36b6111057e5e653；
2. 编译 java\FloodStdout.java 与 java\RawBytes.java；
3. 依次执行 sanity、deadlock、nonutf8、overflow-debug、overflow-release；
4. 将每个用例输出保存到 varch\window\logs\ 下的 .log 文件。

如果 PowerShell 执行策略阻止脚本：

    powershell -ExecutionPolicy Bypass -File .\verify.ps1

## 预期结果（用于判断是否复现）

### 1. sanity
执行 java -version，应能看到 JDK 版本输出，退出码 0。

### 2. 候选 1：deadlock
命令：cargo run --quiet -- deadlock "-cp . FloodStdout"

- 复现时：约 10 秒后打印
  WATCHDOG: still blocked after 10s (deadlock reproduced)
  退出码 124；不会打印 returned Ok(...)。
- 未复现时：很快打印 returned Ok(()) ...，退出码 0。

### 3. 候选 3：nonutf8
命令：cargo run --quiet -- nonutf8 "-cp . RawBytes"

- 复现时：只打印 line1 与 line2-ok，缺少 line3-after-invalid，最后打印 returned Ok(())。
- 未复现时：应能看到 line3-after-invalid。

### 4. 候选 5：overflow
命令：

    cargo run --quiet -- overflow "-cp . RawBytes"
    cargo run --quiet --release -- overflow "-cp . RawBytes"

- debug 复现时：panic，位置约为 src/execute.rs:360（attempt to add with overflow），退出码 101。
- release 复现时：JVM 报 Invalid maximum heap size: -Xmx0m 与 Could not create the Java Virtual Machine，Rust 侧打印 returned Err(...)；不应 panic。

## 需要回传的内容

- logs\sanity.log
- logs\deadlock.log
- logs\nonutf8.log
- logs\overflow-debug.log
- logs\overflow-release.log
- 终端完整输出（包含每个 exit= 行）
- 若结果与预期不同，请额外回传 cargo --version、rustc --version、java -version、JAVA_HOME 值。
