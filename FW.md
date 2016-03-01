Hibernate  
必要なもの  
hibernate.cfg.xml(構成ファイル)  
⇒構成ファイルには、データベース接続、リソース・マッピング、およびその他の接続プロパティに関する情報が格納されます  

HibernateUtil.java(ヘルパー・ファイル)  
⇒※configure()をコールし、hibernate.cfg.xml構成ファイルをロードする。次に※SessionFactoryをビルドしてセッション・オブジェクトを取得します。  
まとめると、HibernateUtilクラスで構成ファイルの読み込みとDBとのセッションオブジェクト作成を行う。
<br>
※configure()…構成ファイル呼び出しメソッド  
※SessionFactory…DBセッションの管理
