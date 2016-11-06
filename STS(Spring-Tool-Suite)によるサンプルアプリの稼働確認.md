当ページでは、Eclipse+STSプラグインではなく、STSのインストールによる稼働確認の手順を簡単にまとめる。

### 1.STSのダウンロード＆zipファイルの展開
https://spring.io/tools/sts

### 2.JDK8のダウンロード＆インストール
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html  
※開発はjava1.7で行うが、STSはJDK8以降が必須なのでインストール。  
　
### 3.JAVA_HOMEの設定
コントロールパネルの環境変数から、JAVA_HOMEを「C:\Program Files\Java\jdk1.8.0_111」で登録。

### 4.PATHの設定
コントロールパネルの環境変数から、PATHに「;C:\Program Files\Java\jdk1.8.0_111\bin」を追加。

### 5.EclipseのJREへのパス設定
Window > preference > Java > Installed JREs > Execution Environments
JavaSE-1.8のCompatible JREsについて、チェックを入れる。
（jre1.8.0_111になっているが、チェックが入っていなかった）

### 6.GitHubとSTSの連携を設定する
Eclipse+STSプラグインと同じ手順。

### ７．mavenによるbuild
Eclipse+STSプラグインと同じ手順。

### 8.STSアプリケーションの起動
Eclipse+STSプラグインと同じ手順。
