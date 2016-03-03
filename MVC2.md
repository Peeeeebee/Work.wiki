MVC2とは、Webアプリケーションの構成要素をModel-View-Controllerの3つに分け開発する開発モデル.  
3つの要素はプログラムの構造上独立しているため、あるプログラムの変更が、他のプログラムへ大きな影響を与えるということはない.  
<br>
<br>
Model（JavaBeansにより実装）  
データ保持、DBの接続・操作などを担う部分です。
<br>
View（JSPにより実装）  
リクエストに対する実行結果の表示を担う部分です。Modelと連携しデータの取得、更新を行います。
<br>
Controller（サーブレットにより実装）  
プログラムの制御を担う部分です。 リクエストにあわせ適切なModel、Viewを呼び出し、処理を実行します。  
すべてのリクエストは一旦Controllerで受け、そこから適切なModel、Viewが呼び出されます。
<br>
<br>
webプラウザ→(リクエスト) →Controller→(呼び出し)→Model→(DBデータ取得)→view→Webプラウザ  
webプラウザ→(リクエスト) →Controller→(呼び出し)→view→Webプラウザ  