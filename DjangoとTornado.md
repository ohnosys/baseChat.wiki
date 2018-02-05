# DjangoにあってTornadoにないもの
* 管理画面
* Migration機能
* ORM
* Form

## 代替
* 管理画面 → あきらめる
* Migration機能 →　自分で作る
* ORM →　sqlalchemy
* Form →　WTForms-Tornado + WTForms-Alchemy

# TornadoにあってDjangoにないもの
websocketのサポート
DB等の利用するものの選択の自由度

# 対応表
このリポジトリ内でのDjangoとの対応表

|  | Trnado | Django |
|:---|:---|:---|
|サーバ起動 |`python app.py` |`python managed.py runserver` |
|View	 |handlersディレクトリ内の~_handlers.py |views.py |
|post,get処理の判別 |メソッド名で判別(eg. def post(self):...) |request.methodをif文で判別 |
|urlsとviewの対応 |クラス名(eg. urlが　/ なら　class IndexHandlerを実行) |メソッド名 (eg. urlが　/ なら def index を実行) |
|モデルの設定ファイル |modelsディレクトリ内の各ファイル |models.py |
|モデルのDBへのマイグレーション |各ファイルを実行(注1) |manage.py で migrate |
|フォームの設定 |formディレクトリ内のform.py |form.py |

(注1) このリポジトリだとuser.py, group.py, room.pyの順番で実行
