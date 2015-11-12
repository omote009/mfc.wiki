### プロジェクト定義
強化機能をパーツとして開発し、Mfc　Ver1.0にマージして利用する。

### 開発機能０１：Youtube動画リンク自動取得機能
`
 // DI
 @Resource<br/>
 private ArtistVideoLinkService artistVideoLinkService;

 // 使い方<br/>
 {アーティストコード}の部分を0OKeOmBsMw　等のアーティストコードに置き換える。<br/>
 int status = artistVideoLinkService.automaticAddVideoLinkFromYoutube("{アーティストコード}");
`


