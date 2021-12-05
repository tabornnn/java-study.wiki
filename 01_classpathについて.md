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


## level1

### 最終状態

* jarの中にmainメソッドが存在する。
* 展開すると直下にMain.classが配置されている。

```
$ tree
level1
├── MANIFEST.MF
├── bin
│   └── Main.class
├── jar
│   └── Main.jar
└── src
    └── Main.java
```

### コンパイルの実施

$ pwd
/Users/tabornn/Desktop/tmp/1203/level1

・コンパイルを実施
$ javac -d bin/ -sourcepath src src/*

### マニフェストファイルの作成

・MANIFEST.MF にmainメソッドが格納されているクラスを記載してあげる。
```
$ cat MANIFEST.MF 
Main-Class: Main
```

### jarファイルの作成

```
$ cd bin   (jarファイルの作成はsourcepathに移動してから実施。jar化した時にフォルダ階層が出来上がってしまう。)
$ pwd
/Users/tabornn/Desktop/tmp/1203/level1/bin
$ jar -cvfm ../jar/Main.jar ../MANIFEST.MF ./*  (jarファイルを作成してあげる)
```

### jarの中にあるMainクラスを実行
```
・jarの中にあるMainクラスを実行
$ pwd
/Users/tabornn/Desktop/tmp/1203/level1
$ java -jar jar/Main.jar 
a
```

## level2

### 最終状態

* Mainクラスはjarの中にある
* Mainクラスはpackパッケージの中にある。

```
$ tree
.
├── MANIFEST.MF
├── bin
│   └── pack
│       └── Main.class
├── jar
│   ├── Main.jar
│   └── Main2.jar
└── src
    └── pack
        └── Main.java
```

### コンパイルを実施
```
$ pwd
/Users/tabornn/Desktop/tmp/1203/level2

$ javac -d bin src/pack/Main.java 
```
### マニフェストファイルを作成

Mainクラスがpackパッケージの中に存在することを明記してあげる。

Main.javaには必ず「package pack」を記載する。(じゃないと認識されない)
```
$ cat ../MANIFEST.MF 
Main-Class: pack/Main
```

### jarを作成

```
$ pwd
/Users/tabornn/Desktop/tmp/1203/level2/bin

$ jar -cvfm ../jar/Main.jar ../MANIFEST.MF ./*
```


### jarの中にあるMainクラスを実行

```
$ pwd
/Users/tabornn/Desktop/tmp/1203/level2

$ java -jar jar/Main.jar 
a
```

## level3

### 最終状態

* jar化されていないクラスにmainメソッドがある。
* mainメソッドの中ではjar化されたモジュールを呼び出す。

```
level3
├── bin
│   └── pack
│       └── Main.class
├── jar
│   └── Hello.jar
├── jar_bin
│   └── pack
│       ├── Hello.class
│       └── Hello2.class
├── jar_src
│   └── pack
│       ├── Hello.java
│       └── Hello2.java
└── src
    └── pack
        └── Main.java

```

### マニフェストファイル

jarの中にmainがないからとりあえず今回は不要

### mainメソッドの実行

```
$ pwd
/Users/tabornn/Desktop/tmp/1203/level3/bin

$ java  -cp .:../jar/Hello.jar pack/Main
a
Hello
Hello2
```

## Eclipseにおけるclasspathの設定について

### 外部jarの追加

<img width="1440" alt="スクリーンショット 2021-12-05 16 10 47" src="https://user-images.githubusercontent.com/83579449/144737520-6eb6d85c-adeb-4329-a660-c8bb997fa11a.png">

「Modulepath」ではなく「Classpath」に追加してあげないと動かない。

ModulepathとはJava9から追加された機能である「モジュールシステム」を設定するためのもの。

ここについては今後勉強していかないとな





