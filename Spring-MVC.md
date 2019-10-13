# アーキテクチャ
## フロントコントローラーパターン
![request lifecycle](https://terasolunaorg.github.io/guideline/public_review/_images/RequestLifecycle.png)

### 処理の流れ
①リクエストがくる
①～④リクエストのURLに対応するControllerを実行する
⑤
- Controllerからビジネスロジックを実行する
- Modelに画面に表示する内容を設定する
- 戻り値で画面に表示するViewを指定する
⑥～⑦Controllerの戻り値に対応するViewを表示する

※HandlerとControllerは、同じモノ

# コンポーネント
## DispatcherServlet
処理の流れを制御する司令塔
- リクエストを受け付ける
- URLに対応するControllerを実行する
- Controllerの戻り値に対応する画面（View）を作成する
- リクエストを返す
## HandlerMapping
リクエストに対応するControllerを選択する
※呼び出すクラスを選択する
## HandlerAdapter
Controllerのメソッドを呼び出す
※HandlerMappingが選択したクラスのメソッドを呼び出す
## ViewResolver
Controllerが返却したView名を基に、使用するViewを選択する
## DIコンテナとの連携
アプリケーションコンテキストの構成

## 2種類のアプリケーションコンテキスト
### Webアプリケーション用（親）
- Webアプリケーション全体で１つ
- SpringMVCに依存しないコンポーネントのBeanを登録
- ContextLoaderListenerにより生成／削除される
### DispatcherServlet用（子）
- DispatcherServletのインスタンスごと
- SpringMVCに依存するコンポーネントのBeanを登録
    - Controller，Serviceなど
- DispatcherServletにより生成／削除される

※親子関係になっており、子から親のBeanは使用することができる

# アプリケーションコンテキストのライフサイクル
## ３つのフェーズ
### 初期化
1. Webアプリケーション用のコンテキストを生成する
1. DispatcherServlet用のコンテキストを生成する
### 利用
1. 各種コンテキストからBeanを取得して利用する
### 破棄
1. Webアプリケーション用のコンテキストを削除する
1. DispatcherServlet用のコンテキストを削除する
# Spring MVCのセットアップ
## ライブラリ
ビルド定義（pom.xml／build.gradle）
## ContextLoaderListenerのセットアップ
### web.xml
- リスナークラス：ContextLoaderListener
- Webアプリケーション用のコンテキストクラス：AnnotationConfigWebApplicationContext
    - 設定をアノテーションベースで行うことを宣言
- Webアプリケーション用の設定クラス:AppConfig（独自クラス）
### Webアプリケーション用の設定クラス
- クラス名はweb.xmlで指定した設定クラスと同一にする
- @Configurationを付与したクラスを作成する
## DispatcherServlet
### web.xml
- Servletクラス：DispatcherServlet
- DispatcherServlet用のコンテキストクラス：AnnotationConfigWebApplicationContext
- DispatcherServlet用の設定クラス：WebMvcConfig（独自クラス）
- DispatcherServletを適用するリクエストのURLパターン
### DispatcherServlet用の設定クラス
- クラス名はweb.xmlで指定した設定クラスと同一にする
- @Configurationを付与したクラスを作成する
## CharacterEncodingFilter
### web.xml
- 文字エンコーディングフィルタークラス：CharacterEncodingFilter
- 文字コードの種類
- 強制的にエンコーディングするか否か
- エンコードを適用するURLのパターン
## ViewResolver
### Webアプリケーション用の設定クラス
- JSPを使用する場合、JSP用のViewResolverを設定
### タグライブラリ定義
## JSPにSpringMVCのタグライブラリを利用できるようにする
### web.xml
- 適用するURLのパターン
- 文字コードの種類

※以下をすると、すべてのJSPの先頭にinclude.jspの内容が適用される
web.xml
```XML
<include-prelude>/WEB-INF/include.jsp</include-prelude>
```
include.jsp
```JPS
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>
<%@ taglib prefix="fn" uri="http://java.sun.com/jsp/jstl/functions" %>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
```