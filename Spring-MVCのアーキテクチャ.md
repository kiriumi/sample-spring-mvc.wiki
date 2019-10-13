# フロントコントローラーパターン
![request lifecycle](https://terasolunaorg.github.io/guideline/public_review/_images/RequestLifecycle.png)

## 処理の流れ
①リクエストがくる<br/>
①～④リクエストのURLに対応するControllerを実行する<br/>
⑤<br/>
- Controllerからビジネスロジックを実行する
- Modelに画面に表示する内容を設定する
- 戻り値で画面に表示するViewを指定する
⑥～⑦Controllerの戻り値に対応するViewを表示する<br/>
※HandlerとControllerは、同じモノ

# コンポーネント
# DispatcherServlet
処理の流れを制御する司令塔
- リクエストを受け付ける
- URLに対応するControllerを実行する
- Controllerの戻り値に対応する画面（View）を作成する
- リクエストを返す

# HandlerMapping
リクエストに対応するControllerを選択する
※呼び出すクラスを選択する

# HandlerAdapter
Controllerのメソッドを呼び出す
※HandlerMappingが選択したクラスのメソッドを呼び出す

# ViewResolver
Controllerが返却したView名を基に、使用するViewを選択する

# DIコンテナとの連携
アプリケーションコンテキストの構成

# 2種類のアプリケーションコンテキスト
## Webアプリケーション用（親）
- Webアプリケーション全体で１つ
- SpringMVCに依存しないコンポーネントのBeanを登録
- ContextLoaderListenerにより生成／削除される

## DispatcherServlet用（子）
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
