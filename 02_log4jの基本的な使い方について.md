## 概要

[log4jについて.pdf](https://github.com/tabornnn/java-study/files/7726554/log4j.pdf)

## jarの追加

https://mvnrepository.com/artifact/org.apache.logging.log4j

ここから 「Apache Log4j Core」と「Apache Log4j API5」をダウンロード(Mavenで指定しても良い)

## log4j2の設定ファイル「log4j2.xml」を作成

### 設定内容

「変数」「出力先」「ログレベル」を設定

### ログレベルについて

http://www.nurs.or.jp/~sug/soft/log4j/log4j2.htm

### 配置先

ソースフォルダの直下に置けば自動的に認識してくれる

今回は新たにソースフォルダを作成したが、srcの直下においても反応してくれるはず。

## 使い方

```
                Logger logger = LogManager.getLogger("Logger");

		logger.trace("Start"); // 2017/01/21 06:02:17.154 [main] TRACE test1.Sample Start
		
		int a = 1;
		int b = 2;
		String c = null;
		
		logger.debug("debug"); // 2017/01/21 06:02:17.157 [main] DEBUG test1.Sample debug
		logger.info("info={}", a); // 2017/01/21 06:02:17.159 [main] INFO test1.Sample info=1
		logger.warn("warn={},={}", a, b); // 2017/01/21 06:02:17.159 [main] WARN test1.Sample warn=1,=2
		logger.error("error={}", c); // 2017/01/21 06:02:17.171 [main] ERROR test1.Sample error=null
		logger.trace("End"); // 2017/01/21 06:02:17.172 [main] TRACE test1.Sample End
```
