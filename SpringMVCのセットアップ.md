# ライブラリ
ビルド定義（pom.xml／build.gradle）

# ContextLoaderListenerのセットアップ
## web.xml
- リスナークラス：ContextLoaderListener
- Webアプリケーション用のコンテキストクラス：AnnotationConfigWebApplicationContext
    - 設定をアノテーションベースで行うことを宣言
- Webアプリケーション用の設定クラス:AppConfig（独自クラス）

## Webアプリケーション用の設定クラス
- クラス名はweb.xmlで指定した設定クラスと同一にする
- @Configurationを付与したクラスを作成する

# DispatcherServlet
## web.xml
- Servletクラス：DispatcherServlet
- DispatcherServlet用のコンテキストクラス：AnnotationConfigWebApplicationContext
- DispatcherServlet用の設定クラス：WebMvcConfig（独自クラス）
- DispatcherServletを適用するリクエストのURLパターン

## DispatcherServlet用の設定クラス
- クラス名はweb.xmlで指定した設定クラスと同一にする
- @Configurationを付与したクラスを作成する

# CharacterEncodingFilter
## web.xml
- 文字エンコーディングフィルタークラス：CharacterEncodingFilter
- 文字コードの種類
- 強制的にエンコーディングするか否か
- エンコードを適用するURLのパターン

# ViewResolver
## Webアプリケーション用の設定クラス
- JSPを使用する場合、JSP用のViewResolverを設定
## タグライブラリ定義

# JSPにSpringMVCのタグライブラリを利用できるようにする
## web.xml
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