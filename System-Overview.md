## アプリケーション仕様

本アプリケーションの仕様は以下の通りです。

| 項目 | 説明 |
| :--- | :--- |
| 名称 | QiitaView |
| Android OSバージョン | Android 5.0以上で動作可能です |
| 動作保証対象 | スマートフォンのみ対象です。タブレットは対象外です |

## 工夫したポイント

* Gitフローを活用して、アプリケーション開発を行い機能単位で実装を進めるように取り組みました。
* Gitフローを活用できるように、最初に開発するアプリケーションの大枠（Step1では新着記事のみリスト表示、Step2でタグリストを表示など）を決定し、機能単位でIssueを立てて実装するように進めました。
* Git の Commitメッセージのルールを設けて、Commitの意味と関連するIssueの紐付けが簡単にわかるように開発を進めました。
* Android MVVMフレームワークを活用して開発を行い、アプリケーションの構成をわかりやすく表現できるように実装しました。詳細は以下の「アプリケーション構成」を参照
* アプリケーションのUI部分も日常利用にも違和感のないように実装し、アプリとしてわかりやすいUIで実装するように取り組みました。

## セットアップ手順

1. 提出物「QiitaView」フォルダまたは、https://github.com/ksugawara61/QiitaView のソースコードを cloneしてAndroid Studio で起動してください。
2. Android Studioで起動後「Build」 -> 「Rebuild Project」を選択してください。
3. 手順2完了後に「Generate Signed APK」を選択し、「Next」を選択し下記のkeystore情報を入力してしてください。
4. 手順3完了後「Next」を選択し、「Build Type」が「release」であることを確認し、「Signed Version」の「V1」「V2」のチェックを入れて「Finish」を選択してください。
5. ビルド終了後に作成された apkファイルをAndroid端末にインストールして動作確認してください。
※添付の「qiitaview-release-v1.1.1.apk」ファイルでも動作確認できます。

### キーストア情報

| 項目 | 内容 |
| :--- | :--- |
| ファイル名 | katsuya.jks |
| Key store password | bE5eBhCW |
| Key alias | katsuya |
| Key password | bE5eBhCW |

## セットアップ推奨環境

セットアップの推奨環境は以下の通りです。

| 項目 | 説明 |
| :--- | :--- |
| Android Studio Version | 3.1.3 |
| Gradle Version | 4.6 |
| Android Plugin Version | 3.2.1 |
| Android Plugin Repository | google(), jcenter |

## アプリケーション構成

### アーキテクチャ構成

* 本アプリケーションでは、MVVMフレームワークを活用して実装しています。
* フレームワークは以下のような構成でデータのやり取りを行うように設計しています。
  1. Activity / FragmentはViewModelからのデータの変更通知を受け取るとビューの内容を更新するようにしています。
  2. ViewModelはRepositoryから受け取るデータの監視を行い、変更があった場合にView(Activity / Fragment)にデータを渡すようにしています。
  3. Repositoryはデータ通信全般の管理を行うように実装し、Retrofit経由でAPIからデータを取得しています。本アプリケーションでは実装していませんが、APIから受け取ったデータをModel(Room DB)にキャッシュし、DBにキャッシュがある場合はAPIアクセスを行わずにデータ受信ができるような設計方針で開発しています。

```
Activity / Fragment
            ∟-> ViewModel
                    ∟-> Repository
                            ├-> Remote Data Source(Retrofit API)
                             ∟-> Model(Room DB) ※本アプリケーションでは実装していません。
```


### フォルダ構成

アプリケーションのフォルダ構成は以下の通りです。

```
net.k2o_info.qiitaview
  ├── MainApplication.kt    アプリケーション起動時に呼ばれるクラス
  ├── model                 モデル（データ通信関連）のフォルダ
  │   ├── AppRepository.kt  アプリケーションリポジトリ（リポジトリを介してデータ通信します）
  │   ├── pojo              APIのオブジェクト関連ファイルのフォルダ
  │   │   ├── QiitaArticle.kt
  │   │   ├── QiitaArticleTag.kt
  │   │   ├── QiitaArticleUser.kt
  │   │   └── QiitaTag.kt
  │   └── service           APIのアクセス処理関連ファイルのフォルダ
  │       └── QiitaApiService.kt
  ├── util                  アプリ全般で利用するファイルのフォルダ
  │   └── TimeUtil.kt
  ├── view                  ビュー関連のフォルダ
  │   ├── activity          アクティビティ用フォルダ
  │   │   ├── MainActivity.kt
  │   │   └── TagDetailActivity.kt
  │   ├── binding           DataBindingで利用するカスタム処理関連のフォルダ
  │   │   ├── FlexboxLayoutBindingAdapter.kt
  │   │   └── ImageViewBindingAdapter.kt
  │   ├── fragment          フラグメント用フォルダ
  │   │   ├── ArticleListFragment.kt
  │   │   ├── SettingFragment.kt
  │   │   └── TagListFragment.kt
  │   └── ui                RecyclerView関連のフォルダ
  │       ├── ArticleRecyclerAdapter.kt
  │       ├── TagRecyclerAdapter.kt
  │       └── ViewHolder.kt
  └── viewmodel             ViewModel（ViewとModelを仲介する処理用）フォルダ
      └── fragment          Fragment用ViewModelのフォルダ
          ├── ArticleListViewModel.kt
          └── TagListViewModel.kt
```

### View

* アプリケーションはMainActivityとTagDetailActivityの二つのアクティビティで構成しています。
* MainActivityはBottomNavigationBarをもとに「記事リスト」「タグリスト」「設定」をフラグメントで切り替えられるようにしています。
* TagDetailActivityはタグが選択された際に、タグ（JavaScriptなど）が紐づけられた記事リストを表示するページとして実装しています。

```
MainActivity
    ├-> ArticleListFragment -> ArticleRecyclerAdapter -> (ChromeCustomTabへ遷移)
    ├-> TagListFragment -> TagRecyclerAdapter -> TagDetailActivityへ遷移
    ∟-> SettingFragment

TagDetailActivity -> ArticleListFragment -> (ChromeCustomTabへ遷移)
```

### ViewModel

* ビューモデルはView(Activity / Fragment)に対して、1対1関係となるように実装しています。
* 本アプリケーションでは、記事とタグのデータ通信の仕組みがあるため、ArticleListFragmentとTagListFragmentに対応するViewModelを実装しています。

```
ArticleListFragment -> ArticleListViewModel
TagListFragment -> TagListViewModel
```

### Model

* データの取得周りの処理についてまとめており、Qiita APIから記事リスト、タグリストを取得する処理を実装しています。
* ModelはRepositoryを介してデータ通信するように実装しており、**AppRepository -> QiitaApiService** となるようにしています。
* また、本アプリケーションでは実装していませんが、**Repository -> Model(Room DB) -> Remote Data Source(Retrofit)** とできるような構成にしており、将来的にはModelでキャッシュ処理を仲介するような仕組みにしています。