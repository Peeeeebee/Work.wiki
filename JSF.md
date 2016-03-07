まずデザインするにあたって、3種類のxhtmlに分けられることを理解する。  
1.パーツ  
→ヘッダーなど、各種パーツ   
2.テンプレート  
→画面構成のテンプレートファイル(パーツを呼び出し)  
3.クライアント  
→表示元になる画面(テンプレートを呼び出し)
<br>
<br>  
パーツで使うタグ  
<ui:composition>  
→パーツデータの範囲指定(使わなくてもOK)  
<br>
テンプレートで使うタグ  
<ui:insert>  
→表示データの読み込み場所に名前を付ける サンプル <ui:insert name ="top">  
<ui:include>  
→表示データ取り込み元ファイルの指定 サンプル <ui:include src ="/header.xhtml" />  
<br>
クライアント(テンプレートを利用する画面)で使うタグ  
<ui:composition>  
→template属性必須　使用するテンプレートを指定 サンプル <ui:composition template="/templates/template.xhtml">  
<ui:define>  
→表示データの場所を指定(insertと対応) サンプル <ui:define name ="content">  
<ui:include>
→表示データ取り込み元ファイルの指定 サンプル <ui:include src="content.xhtml" />
