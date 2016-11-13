当ページでは、EGit（EclipseのGitプラグイン）でCloseがエラーになる場合の対処を簡単にまとめる。

### 1.事象
EGitでリモートリポジトリからローカルPCにCloneしようとすると、以下のエラーが発生して先に進めなくなった。
![Installed JREs](images/EGit_clone_error01.PNG)

エラーメッセージに*「Eclipse のerror logを見よ」*とあるので、実際に見てみる。
![Installed JREs](images/EGit_clone_error02.PNG)

「org.eclipse.equinox.Security.sotrage」辺りにげんいんがあるらしい。ググると、認証に失敗しているようだ。

### 2.対策
ローカルPC上にある以下のファイル「secure_storage」を物理削除する。ファイルの場所は以下。
![Installed JREs](images/EGit_clone_error03.PNG)

おそらく、何らかの認証の設定が残っていたらしい。これが邪魔していた。

削除してCloneを再実行すると、想定通りに無事完了！
