### 新しいActivityを追加しよう
1. 新しいActivityを追加する
1. MainActivityから遷移できるようにする
1. エミュレータで確認

### ポイント
* #### Activity(アクティビティ)
Androidアプリの画面、ボタンや画像などのオブジェクト（View）を持つコンポーネント。  
Androidの基本要素であり、ライフサイクルなど重要なポイントはあるが、今回は`onCreate`メソッドで処理が開始されるということを理解していれば良い。

* #### Intent(インテント)
コンポーネント間のメッセージのやり取りをする機能、「ActivityからActivityに遷移する」機能だと思っておけばよい。

* #### onClickイベント
イベント（ボタンが押されたなど）などを検知して処理を行うコールバック関数。
今回は一番簡易なやり方でやる。
>コールバック関数とは、ある関数の中でコールバックしてもらう関数をあらかじめ教えておき、呼び出されるのを待つことである。

---
#### 1.新しいActivityを追加する
1. MainActivityがあるパッケージを選択し、右クリック（副ボタン）、New->packege
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l0100.png)

1. 「Lesson2」と入力
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l0200.png)

1. Lesson2パッケージを選択し、右クリック（副ボタン）、New->Activity->EmptyActivity
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l0300.png)

1. 「Activity Name」に「Lesson2Activity」と入力
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l0400.png)

1. manifestフォルダの「AndroidManifest.xml」を開き、`<activity android:name=".Lesson2.Lesson2Activity"></activity>`が追加されていることを確認
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l0500.png)

1. res->layout->activity_lesson2.xmlを開いて、Widgets->Plan TextViewを選択し、画面の真ん中くらいをクリック
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l0600.png)

1. 「Componet Tree」のtextViewを選択し、「Properties」に設定する  
```plan
text:「Lesson2」
textSize:「72」
```  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l0700.png)

1. 「Text」タブでxmlを確認してみよう  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l0800.png)
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.zawa.android_lesson.Lesson2.Lesson2Activity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Lesson2"
        android:id="@+id/textView"
        android:layout_centerVertical="true"
        android:layout_centerHorizontal="true"
        android:textSize="72dp" />
</RelativeLayout>
```  
---
#### 2. MainActivityから遷移できるようにする
1. res->layout->activity_main.xmlを開いて、Widgets->Buttonを選択し、画面の真ん中くらいをクリック
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l0900.png)

1. 追加したボタンをダブルクリックし設定
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l1000.png)

```plan
text:「Lesson2」
id:「mv_l2_btn」
```  

1. 「Text」タブでxmlを確認してみよう  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l1200.png)
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.zawa.android_lesson.MainActivity">

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Lesson2"
        android:id="@+id/mv_l2_btn"
        android:layout_centerVertical="true"
        android:layout_centerHorizontal="true"
        android:onClick="mvL2btn" />
</RelativeLayout>
```  

1. MainActivity.javaにボタンに設定したonClickに対応したメソッドを作成し、Lesson2Activityに遷移出来るようにする。
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l1300.png)  

```java
// 追加する
public void mvL2btn(View v){
    Intent intent = new Intent(getApplicationContext(), Lesson2Activity.class);
    startActivity(intent);
}
```  
---
#### 3.エミュレータで確認
1. 「▶︎」で実行　※エミュレータを閉じた場合は起動から
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l1301.png)  

1. Congratulations！  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l1400.png)  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson2/l1500.png)  

---
#### ソース
AndroidManifest.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.zawa.android_lesson">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity android:name=".Lesson2.Lesson2Activity"></activity>
    </application>

</manifest>
```

MainActivity.java
```java
package com.example.zawa.android_lesson;

import android.content.Intent;
import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.view.View;

import com.example.zawa.android_lesson.Lesson2.Lesson2Activity;


public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }

    // 追加する
    public void mvL2btn(View v){
        Intent intent = new Intent(getApplicationContext(), Lesson2Activity.class);
        startActivity(intent);
    }

}
```  

activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.zawa.android_lesson.MainActivity">

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Lesson2"
        android:id="@+id/mv_l2_btn"
        android:layout_centerVertical="true"
        android:layout_centerHorizontal="true"
        android:onClick="mvL2btn" />

</RelativeLayout>
```

Lesson2Activity.java
```java
package com.example.zawa.android_lesson.Lesson2;

import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;

import com.example.zawa.android_lesson.R;

public class Lesson2Activity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_lesson2);
    }
}
```  

activity_lesson2.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.example.zawa.android_lesson.Lesson2.Lesson2Activity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Lesson2"
        android:id="@+id/textView"
        android:layout_centerVertical="true"
        android:layout_centerHorizontal="true"
        android:textSize="72dp" />
</RelativeLayout>
```

### 解説（予定）
