Detailed information on developing in the webrtc github repo can be found in the WebRTC GitHub repo developer's guide.

The development AppRTC server can be accessed by visiting http://localhost:8080.

Running AppRTC locally requires Google App Engine SDK for Python, Node.js and Grunt.

Follow the instructions on Node.js website, Python PIP and on Grunt website to install them.

When Node.js and Grunt are available you can install the required dependencies running npm install and pip install -r requirements.txt from the project root folder.

Before you start the AppRTC dev server and everytime you update the source code you need to recompile the App Engine package by running grunt build.

Start the AppRTC dev server from the out/app_engine directory by running the Google App Engine SDK dev server,

webrtc githubリポジトリでの開発に関する詳細な情報はWebRTC GitHubリポジトリ開発者ガイドにあります。

開発用AppRTCサーバーは、http：// localhost：8080にアクセスしてアクセスできます。

AppRTCをローカルで実行するには、Python、Node.js、およびGrunt用のGoogle App Engine SDKが必要です。

Node.js Webサイト、Python PIP、およびGrunt Webサイトの指示に従ってインストールしてください。

Node.jsとGruntが利用可能になったら、プロジェクトルートフォルダからnpm installとpip install -r requirements.txtを実行して必要な依存関係をインストールできます。

AppRTC開発サーバーを起動してソースコードを更新するたびに、grunt buildを実行してApp Engineパッケージを再コンパイルする必要があります。

Google App Engine SDK開発サーバーを実行して、out / app_engineディレクトリからAppRTC開発サーバーを起動します。
```
<path to sdk>/dev_appserver.py ./out/app_engine
```