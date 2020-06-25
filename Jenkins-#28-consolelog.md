Started by user ligong
Running as SYSTEM
Building in workspace D:\Program Files\Jenkins\workspace\demo
[WS-CLEANUP] Deleting project workspace...
[WS-CLEANUP] Deferred wipeout is used...
[WS-CLEANUP] Done
using credential 316e85df-8d3e-4479-92e0-00baf104667c
Cloning the remote Git repository
Cloning repository git@github.com:lingr7/CommunicationSystemSimulation.git
 > git.exe init D:\Program Files\Jenkins\workspace\demo # timeout=10
Fetching upstream changes from git@github.com:lingr7/CommunicationSystemSimulation.git
 > git.exe --version # timeout=10
using GIT_SSH to set credentials 
 > git.exe fetch --tags --force --progress -- git@github.com:lingr7/CommunicationSystemSimulation.git +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git.exe config remote.origin.url git@github.com:lingr7/CommunicationSystemSimulation.git # timeout=10
 > git.exe config --add remote.origin.fetch +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git.exe config remote.origin.url git@github.com:lingr7/CommunicationSystemSimulation.git # timeout=10
Fetching upstream changes from git@github.com:lingr7/CommunicationSystemSimulation.git
using GIT_SSH to set credentials 
 > git.exe fetch --tags --force --progress -- git@github.com:lingr7/CommunicationSystemSimulation.git +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git.exe rev-parse "refs/remotes/origin/master^{commit}" # timeout=10
 > git.exe rev-parse "refs/remotes/origin/origin/master^{commit}" # timeout=10
Checking out Revision 9b48006fb2c2306bddff3e231ee51e44df8762cd (refs/remotes/origin/master)
 > git.exe config core.sparsecheckout # timeout=10
 > git.exe checkout -f 9b48006fb2c2306bddff3e231ee51e44df8762cd # timeout=10
Commit message: "fix"
 > git.exe rev-list --no-walk 9b48006fb2c2306bddff3e231ee51e44df8762cd # timeout=10
[demo] $ cmd.exe /C "E:\programe\maven\bin\mvn.cmd -s F:\github_room\CommunicationSystemSimulation\pom.xml -gs C:\Users\lin_wtg_edu\.m2\settings.xml test && exit %%ERRORLEVEL%%"
[WARNING] 
[WARNING] Some problems were encountered while building the effective settings
[WARNING] Expected root element 'settings' but found 'project' (position: START_TAG seen ...apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">... @4:109)  @ F:\github_room\CommunicationSystemSimulation\pom.xml, line 4, column 109
[WARNING] 
[INFO] Scanning for projects...
[WARNING] 
[WARNING] Some problems were encountered while building the effective model for com.tanrong:mock:jar:1.0-SNAPSHOT
[WARNING] 'build.plugins.plugin.version' for org.apache.maven.plugins:maven-compiler-plugin is missing. @ line 157, column 25
[WARNING] The expression ${artifactId} is deprecated. Please use ${project.artifactId} instead.
[WARNING] The expression ${version} is deprecated. Please use ${project.version} instead.
[WARNING] 
[WARNING] It is highly recommended to fix these problems because they threaten the stability of your build.
[WARNING] 
[WARNING] For this reason, future Maven versions might no longer support building such malformed projects.
[WARNING] 
[INFO] 
[INFO] --------------------------< com.tanrong:mock >--------------------------
[INFO] Building mock 1.0-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ mock ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory D:\Program Files\Jenkins\workspace\demo\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ mock ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 13 source files to D:\Program Files\Jenkins\workspace\demo\target\classes
[WARNING] /D:/Program Files/Jenkins/workspace/demo/src/main/java/com/tanrong/sourceCode/shannonFano/ShannonFano.java: D:\Program Files\Jenkins\workspace\demo\src\main\java\com\tanrong\sourceCode\shannonFano\ShannonFano.java使用了未经检查或不安全的操作。
[WARNING] /D:/Program Files/Jenkins/workspace/demo/src/main/java/com/tanrong/sourceCode/shannonFano/ShannonFano.java: 有关详细信息, 请使用 -Xlint:unchecked 重新编译。
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ mock ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] Copying 62 resources to 
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ mock ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 10 source files to D:\Program Files\Jenkins\workspace\demo\target\test-classes
[INFO] 
[INFO] --- maven-surefire-plugin:2.20.1:test (default-test) @ mock ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running AllTest
encode
1 1 1 0 0 0 1 1 1 0 0 0 1 1 1 
====================
encode
1 0 1 0 1 
====================
encode
1 0 1 1 0 1 0 
====================
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.681 s - in AllTest
[INFO] Running com.tanrong.channel.BSCTest
test1
send
1 0 1 1 1 0 
====================
test3
send
1 1 1 1 1 0 
====================
test2
send
1 0 1 1 1 0 
====================
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s - in com.tanrong.channel.BSCTest
[INFO] Running com.tanrong.channelCode.ChannelCodeUtilTest
test1
encode
1 0 1 0 1 
====================
decode
1 0 1 0 1 
====================
test2
encode
1 1 1 0 0 0 1 1 1 0 0 0 1 1 1 
====================
decode
1 0 1 0 1 
====================
test3
encode
1 1 1 0 0 0 1 1 1 0 0 0 1 1 1 
====================
decode
1 0 1 0 1 
====================
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s - in com.tanrong.channelCode.ChannelCodeUtilTest
[INFO] Running com.tanrong.channelCode.TestHamming
encode
1 0 1 1 0 1 0 
====================
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in com.tanrong.channelCode.TestHamming
[INFO] Running com.tanrong.MainTest
信源编码器:无编码
信道编码器:无编码
信道:给定符号0，1各自错误概率0.1 0.2
原始序列
0 1 0 1 0 1 0 1 
====================
信源编码后序列
0 1 0 1 0 1 0 1 
====================
信道编码后序列
0 1 0 1 0 1 0 1 
====================
信道传输后序列
0 1 1 1 0 0 0 1 
====================
信道解码后序列
0 1 1 1 0 0 0 1 
====================
信源解码后序列
0 1 1 1 0 0 0 1 
====================
信道编码后的信息传输效率:100.00%
整个通信过程中的误比特率:25.00%
信道编译码过程中产生的误码率:25.00%
信源编码器:无编码
信道编码器:Hamming（7，4）码
信道:给定错误概率为0.1的BSC信道
原始序列
0 0 0 1 0 0 1 0 0 
====================
信源编码后序列
0 0 0 1 0 0 1 0 0 
====================
信道编码后序列
0 0 0 1 0 0 1 1 0 0 1 0 0 
====================
信道传输后序列
0 0 0 1 0 0 1 1 0 0 1 0 0 
====================
信道解码后序列
0 0 0 1 0 0 1 0 0 
====================
信源解码后序列
0 0 0 1 0 0 1 0 0 
====================
信道编码后的信息传输效率:69.23%
整个通信过程中的误比特率:0.00%
信道编译码过程中产生的误码率:0.00%
信源编码器:无编码
信道编码器:3次重复编码
信道:理想信道
原始序列
1 1 1 0 0 0 0 1 1 1 1 1 0 1 1 
====================
信源编码后序列
1 1 1 0 0 0 0 1 1 1 1 1 0 1 1 
====================
信道编码后序列
1 1 1 1 1 1 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 0 0 0 1 1 1 1 1 1 
====================
信道传输后序列
1 1 1 1 1 1 1 1 1 0 0 0 0 0 0 0 1 1 1 0 0 0 0 0 0 1 1 0 0 0 1 1 1 0 1 1 1 0 0 1 1 1 1 1 1 
====================
信道解码后序列
1 1 1 0 0 1 0 0 1 0 1 1 0 1 1 
====================
信源解码后序列
1 1 1 0 0 1 0 0 1 0 1 1 0 1 1 
====================
信道编码后的信息传输效率:33.33%
整个通信过程中的误比特率:20.00%
信道编译码过程中产生的误码率:20.00%
信源编码器:二进制香农-费诺编码
信道编码器:无编码
信道:给定符号0，1各自错误概率0.1 0.3
原始序列
1 1 0 1 0 1 0 0 
====================
信源编码后序列
1 1 0 1 0 1 0 0 
====================
信道编码后序列
1 1 0 1 0 1 0 0 
====================
信道传输后序列
1 0 0 1 0 1 0 0 
====================
信道解码后序列
1 0 0 1 0 1 0 0 
====================
信源解码后序列
1 0 0 1 0 1 0 0 
====================
信道编码后的信息传输效率:100.00%
整个通信过程中的误比特率:12.50%
信道编译码过程中产生的误码率:12.50%
信源编码器:二进制香农-费诺编码
信道编码器:Hamming（7，4）码
信道:给定错误概率为0.1的BSC信道
原始序列
0 0 1 0 0 0 0 0 1 
====================
信源编码后序列
0 0 1 0 0 0 0 0 1 
====================
信道编码后序列
1 1 0 0 0 1 0 1 0 0 0 0 1 
====================
信道传输后序列
0 1 0 0 0 1 0 1 0 0 0 1 0 
====================
信道解码后序列
0 0 1 0 0 0 0 1 0 
====================
信源解码后序列
0 0 1 0 0 0 0 1 0 
====================
信道编码后的信息传输效率:69.23%
整个通信过程中的误比特率:22.22%
信道编译码过程中产生的误码率:22.22%
信源编码器:二进制香农-费诺编码
信道编码器:3次重复编码
信道:理想信道
原始序列
0 0 1 1 1 0 0 0 1 1 0 0 1 1 1 
====================
信源编码后序列
1 1 0 0 0 1 1 1 0 0 1 1 0 0 0 
====================
信道编码后序列
1 1 1 1 1 1 0 0 0 0 0 0 0 0 0 1 1 1 1 1 1 1 1 1 0 0 0 0 0 0 1 1 1 1 1 1 0 0 0 0 0 0 0 0 0 
====================
信道传输后序列
1 1 1 1 1 1 0 0 0 0 0 0 0 1 0 0 1 1 1 1 1 1 1 1 0 0 1 0 0 0 1 1 0 1 1 1 1 0 1 0 0 0 0 1 0 
====================
信道解码后序列
1 1 0 0 0 1 1 1 0 0 1 1 1 0 0 
====================
信源解码后序列
0 0 1 1 1 0 0 0 1 1 0 0 0 1 1 
====================
信道编码后的信息传输效率:33.33%
整个通信过程中的误比特率:6.67%
信道编译码过程中产生的误码率:6.67%
信源编码器:二进制霍夫曼编码
信道编码器:无编码
信道:给定符号0，1各自错误概率0.1 0.3
原始序列
1 1 1 1 1 0 0 0 
====================
信源编码后序列
1 1 1 1 1 0 0 0 
====================
信道编码后序列
1 1 1 1 1 0 0 0 
====================
信道传输后序列
1 1 1 1 1 0 0 1 
====================
信道解码后序列
1 1 1 1 1 0 0 1 
====================
信源解码后序列
1 1 1 1 1 0 0 1 
====================
信道编码后的信息传输效率:100.00%
整个通信过程中的误比特率:12.50%
信道编译码过程中产生的误码率:12.50%
信源编码器:二进制霍夫曼编码
信道编码器:Hamming（7，4）码
信道:给定错误概率为0.1的BSC信道
原始序列
0 0 1 0 0 0 0 0 0 
====================
信源编码后序列
1 1 0 1 1 1 1 1 1 
====================
信道编码后序列
0 0 1 0 1 0 1 1 1 1 1 1 1 
====================
信道传输后序列
0 1 1 1 1 0 1 1 1 1 0 1 0 
====================
信道解码后序列
1 1 0 1 1 1 0 1 0 
====================
信源解码后序列
0 0 1 0 0 0 1 0 1 
====================
信道编码后的信息传输效率:69.23%
整个通信过程中的误比特率:22.22%
信道编译码过程中产生的误码率:22.22%
信源编码器:二进制霍夫曼编码
信道编码器:3次重复编码
信道:理想信道
原始序列
0 0 1 0 1 1 0 1 0 0 1 0 1 1 1 
====================
信源编码后序列
0 0 1 0 1 1 0 1 0 0 1 0 1 1 1 
====================
信道编码后序列
0 0 0 0 0 0 1 1 1 0 0 0 1 1 1 1 1 1 0 0 0 1 1 1 0 0 0 0 0 0 1 1 1 0 0 0 1 1 1 1 1 1 1 1 1 
====================
信道传输后序列
0 1 1 0 0 1 0 1 1 0 0 1 1 1 1 1 0 1 1 0 0 1 1 1 0 0 0 0 0 0 0 1 1 0 0 0 1 1 1 0 0 1 0 1 1 
====================
信道解码后序列
1 0 1 0 1 1 0 1 0 0 1 0 1 0 1 
====================
信源解码后序列
1 0 1 0 1 1 0 1 0 0 1 0 1 0 1 
====================
信道编码后的信息传输效率:33.33%
整个通信过程中的误比特率:13.33%
信道编译码过程中产生的误码率:13.33%
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.035 s - in com.tanrong.MainTest
[INFO] Running com.tanrong.sourceCode.SourceCodeUtilTest
sourceEncodeResult
1 0 1 0 1 1 0 0 
====================
sourceDecodeResult
1 0 1 0 1 1 0 0 
====================
original
1 0 1 0 1 1 0 0 
====================
sourceEncodeResult
1 0 1 0 1 1 0 0 
====================
sourceDecodeResult
1 0 1 0 1 1 0 0 
====================
original
1 0 1 0 1 1 0 0 
====================
sourceEncodeResult
1 0 1 0 1 1 0 0 
====================
sourceDecodeResult
1 0 1 0 1 1 0 0 
====================
original
1 0 1 0 1 1 0 0 
====================
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s - in com.tanrong.sourceCode.SourceCodeUtilTest
[INFO] Running mockTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in mockTest
[INFO] Running NewTest
encode
1 1 1 0 0 0 1 1 1 0 0 0 1 1 1 
====================
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s - in NewTest
[INFO] Running TestHamming
encode
1 0 1 1 0 1 0 
====================
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in TestHamming
[INFO] Running TestNocode
encode
1 0 1 0 1 
====================
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s - in TestNocode
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  3.873 s
[INFO] Finished at: 2020-06-25T10:39:59+08:00
[INFO] ------------------------------------------------------------------------
Finished: SUCCESS
