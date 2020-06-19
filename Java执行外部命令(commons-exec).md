标签： java commons exec shell process

---

Java创建子进程(Process)执行外部命令底层的方法是new ProcessBuilder().start()或Runtime.getRuntime().exec()。

Apache commons-exec对底层进行封装，提供了更加详细的设置和监控方法。

## pom.xml
```xml
<dependency>
	<groupId>org.apache.commons</groupId>
	<artifactId>commons-exec</artifactId>
	<version>1.3</version>
</dependency>
```
## CmdHelper.java
```java
import java.io.IOException;
import java.io.OutputStream;

import org.apache.commons.exec.CommandLine;
import org.apache.commons.exec.DefaultExecuteResultHandler;
import org.apache.commons.exec.DefaultExecutor;
import org.apache.commons.exec.ExecuteWatchdog;
import org.apache.commons.exec.Executor;
import org.apache.commons.exec.PumpStreamHandler;
import org.apache.commons.exec.ShutdownHookProcessDestroyer;

public class CmdHelper {
	/**
	 * @param commandLine: 命令行
	 * @param out: 输出流
	 * @param timeout: 超时
	 * @return DefaultExecuteResultHandler
	 */
	public static DefaultExecuteResultHandler exeCommand(CommandLine commandLine, OutputStream out, long timeout) {
		PumpStreamHandler pumpStreamHandler = null;
		if (null == out) {
			pumpStreamHandler = new PumpStreamHandler();
		} else {
			pumpStreamHandler = new PumpStreamHandler(out);
		}

		DefaultExecutor executor = new DefaultExecutor();
		DefaultExecuteResultHandler cmdHandler = new DefaultExecuteResultHandler(executor);
		executor.setStreamHandler(pumpStreamHandler);
		ShutdownHookProcessDestroyer processDestroyer = new ShutdownHookProcessDestroyer();
		executor.setProcessDestroyer(processDestroyer);//主进程退出销毁子进程
		
		if (timeout <= 0) {
			timeout = ExecuteWatchdog.INFINITE_TIMEOUT;
		}
		ExecuteWatchdog watchdog = new ExecuteWatchdog(timeout);
		executor.setWatchdog(watchdog); //控制超时
		
		try {
			executor.execute(commandLine, cmdHandler);
		} catch (IOException e) {
			e.printStackTrace();
		}
		return cmdHandler;
	}

	public static void main(String[] args) throws InterruptedException {
		CommandLine command = CommandLine.parse("ping 127.0.0.1 -n 10");
		DefaultExecuteResultHandler result = CmdHelper.exeCommand(command, null, 3000);
		result.waitFor();//等待执行结果
		if (result.getException() != null) {
			System.out.println(result.getException().getMessage());
		} else {
			System.out.println("Process success exit: " + result.getExitValue());
		}
	}
}
```

## 参考
1. https://www.cnblogs.com/kingcucumber/p/3180146.html