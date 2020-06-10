GitHubにPublishしたVisual StudioやUnityのプロジェクトの変更を、GitHubに反映させる手順。

- Visual Studioならすべてを保存、UnityならFile > Save、File > Save Projectを実行して、変更を保存
- GitHub Desktopを起動
- Fileメニューから、Optionsを選択
- GitHub.comがサインイン済みの時は、Sign outをクリックする
- Sign in ボタンをクリックして、GitHubアカウントでサインイン
- 左上のリポジトリー名のボタンをクリックして、変更したプロジェクトを選択
- *Summary*欄に、変更内容を簡潔に記載
- *Commit to master*ボタンをクリック

以上の手順を**コミット**といい、変更点がローカルPCのGitリポジトリーに保存される。コミットは、1作業ごとに行うぐらい小まめに行う。

ある程度、まとまった作業が進んだり、その日の最後に以下の手順で変更をGitHubにプッシュする。

- 右上の*Push*ボタンをクリックする
- *Push*ではなく*Pull origin*のようになっていたら、クリックすると*Push*に変わるので、改めて*Push*する

以上を**プッシュ**といい、ローカルに記録したコミット内容が、ネットワーク上のGitHubに保存される。その日の最後には、必ずプッシュしておく。

