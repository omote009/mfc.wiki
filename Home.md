### プロジェクト定義
強化機能をパーツとして開発し、Mfc　Ver1.0にマージして利用する。

### 開発機能０１：Youtube動画リンク自動取得機能
**コード例  0OKeOmBsMw はアーティストコード**<br/>
<br/>
 @Resource<br/>
 private ArtistVideoLinkService artistVideoLinkService;<br/>

 int status = artistVideoLinkService.automaticAddVideoLinkFromYoutube("0OKeOmBsMw");<br/>

 **機能<br/>** 
<br/> 
1. 指定したアーティストコードでアーティストマスタテーブルから「アーティスト名」を取得する。<br/>
2. "アーティスト名"で、Google検索を行い、youtube動画のみを100件取り出す。<br/>
3. タイトルの先頭にアーティスト名があり、「MV」「Musicvideo」「ミュージックビデオ」が含まれる結果のみ抽出する。<br/>
4. URLから動画キーのみ取り出し、すでにDBに登録済かを検査し、登録済ならスキップする。<br/>
5. 登録済でなければ、URLを再構築して「アーティストリンク」テーブルにinsertする。<br/>
6. 取得した100件すべてに対して繰り返す。statusに更新したレコード数を返す。<br/>

**MFC Ver1.0へのマージ方法<br/>**
<br/>
1. mfc.beans　パッケージに以下のファイルをコピー<br/>
&nbsp; &nbsp;    GoogleSearchResult.java<br/>
2. mfc.service　パッケージに以下のファイルをコピー<br/>
&nbsp; &nbsp;    ArtistVideoLinkService.java<br/>
3. mfc.enums パッケージをすべてコピー<br/>
4. mfc.utilities パッケージをすべてコピー<br/>
5. mfc.webtools　パッケージをすべてコピー<br/>

** 追加必要ライブラリ<br/>
 ・htmlcleaner-2.15.jar<br/>
 ・org.apache.httpcomponents.httpclient_4.5.1.jar<br/>
 ・org.apache.httpcomponents.httpcore_4.4.3.jar<br/>