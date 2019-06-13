Welcome to the KUMIWAKE wiki!

# JavaファイルからKotlinファイルへの変換
***

IntelliJ IDEAを使用すると、JavaファイルをKotlinに変換できます。

### JavaファイルをKotlinに変換するには
メインメニューで、コードメニューをポイントします。

Java ファイルを Kotlin ファイルに変換を選択します。

作成されたKotlinファイルは、元のJavaファイルの代わりに表示されます。

<br />

# Viewの取得

Kotlinではidから直接viewをとれる。

```xml:aaaaa

<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="com.example.hoge.hoge.activity.MainActivity">

    <TextView
        android:id="@+id/feed"
        android:layout_width="match_parent"
        android:layout_height="match_parent">
    </TextView>

</android.support.constraint.ConstraintLayout>

```

### Javaでは

```java

TextView text = (TextView)findViewById(R.id.feed);
text.setext("hogehoge");

```

### Kotlinでは

```feed.text = "hogehoge"```



