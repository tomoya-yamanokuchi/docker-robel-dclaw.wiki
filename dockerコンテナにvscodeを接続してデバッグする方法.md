## 事前作業：mujocoパスの追加
- vscodeのリモートコンテナ機能でdockerコンテナに入ると一部のパスが存在しないことになってしまう問題がある
- 今回の場合では vscodeのターミナル上で /home/${USER}` 直下のmujocoパスが `LD_LIBRARY_PATH` から消えてしまうことが確認できた
- そのため、このままであれば`import mujoco-py` ができない
- ローカルと同じように以下のパスを追加する必要がある
> LD_LIBRARY_PATH /home/${USER}/.mujoco/mujoco200/bin:${LD_LIBRARY_PATH}

**＜すでに docker image を作成している場合＞**
- 次のセクションで紹介している作業完了後に，vscodeのターミナル内でパスを追加

**＜まだ docker image を作成していない場合＞**
- Dockerファイル内に以下を追加してからbuidする
> ENV LD_LIBRARY_PATH /home/${USER}/.mujoco/mujoco200/bin:${LD_LIBRARY_PATH}

(ユーザー名は環境変数として受け渡せないのでハードコーディングするしかない？)

## メイン作業
1. ターミナルでdockerコンテナを起動 
2. vscode 左側のメニューバーから `Remote Explore` を選択する
3. 1で起動したコンテナ名が表示されているので，右クリックして `Attach to Container` を選択
4. 新しいvscodeのウィンドウが起動するので左側メニューバーから`Explore`をクリック，その後`Open Folder`をクリック
5. コンテナ内のワークスペースの候補が表示されるので，所望のディレクトリを選択してOKする
6. 選択したワークスペースでvscodeが起動し，少し待つとワークスペース内のファイルが表示される
7. ワークスペース直下に`.vscode/extensions.json` があれば `Do you want to install the recommended extensions for this repository?`というメッセージが表示されているはずなのでエクステンションをinstallする
8. pythonを実行する


## vscode上で作成したファイル・ディレクトリがroot権限になってしまうのを避ける方法
- vscodeのGUI上でファイル作成・ディレクトリ作成を普通にするとroot権限になってしまいローカルから編集できない
- 専用のjsonファイルに設定を追加することでroot権限になるのを防げる
- 具体的には以下のファイルを編集する
 `~/.config/Code/User/globalStorage/ms-vscode-remote.remote-containers/imageConfigs/${docker_image_name}.json` 
- 上記ファイルの中に `"remoteUser": "${username}"`を追加する（この`${username}`は起動しているコンテナのユーザ名に一致させる，不一致だとエラーattachでエラーになる）
- （上記ファイルを編集後，すでにvscodeでattachしていた場合には一度終了して再度attachし直すことでuser権限でファイル作成できるようになる）
- 参考：https://code.visualstudio.com/docs/remote/attach-container

## workspaceFolderの変更
- vscodeでコンテナに接続する際のワークスペースを変更したい場合には

 `~/.config/Code/User/globalStorage/ms-vscode-remote.remote-containers/imageConfigs/${docker_image_name}.json` 

を編集する

- 例：変更前
```
{
	"workspaceFolder": "/home/tomoya-y/workspace/my_repository1"
}
```
- 例：変更後
```
{
	"workspaceFolder": "/home/tomoya-y/workspace/my_repository2"
}
```


## attchのレベルについて（imageレベル・コンテナ名レベル）

- ddd
