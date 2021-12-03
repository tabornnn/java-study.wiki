## classpathとは

* classpassは、Javaの実行環境がクラスファイルやほかのソースファイルを検索するためのパス
* mainメソッドが記述されているソースコードと同じフォルダ内に他のソースファイルも保存されていれば、クラスファイルを設定する必要はない
* 他のフォルダにソースファイルやクラスファイル、jarファイルなどを保存している場合はクラスパスを設定する必要がある。

## classpathの設定方法

* コマンドでコンパイルや実行するときに-classpathオプションを指定する方法
* CLASSPATH環境変数を設定する方法

## -classpathオプションを利用する方法

フォルダ構造

```
.
├── ClassPathMain.java
└── DirA
    ├── DirB
    │   └── Hero2.java
    └── Hero.java
```

Hero.javaとHero2.javaはMainの中で呼び出している。

しかし、異なるフォルダに配置されているためclasspathを指定してあげないとコンパイルできない。

この時、以下のコマンドでコンパイルできる。

`
javac -cp .:DirA:DirA.DirB ClassPathMain.java
`

:でフォルダを区切って指定する。

結果として以下のようにclassファイルが作成された。
```
.
├── ClassPathMain.class
├── ClassPathMain.java
└── DirA
    ├── DirB
    │   ├── Hero2.class
    │   └── Hero2.java
    ├── Hero.class
    └── Hero.java
```

実行するときはクラスパスを指定しなくても実行できる。
```
java ClassPathMain
```



