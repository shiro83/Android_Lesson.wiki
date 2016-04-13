### いろいろなonClickイベント

---
#### 1.レイアウトのxmlに直接入力する(Lesson2)
1. MainActivityがあるパッケージを選択し、右クリック（副ボタン）、New->packegeで「Lesson3」を作成  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l0100.png)

1. Lesson3パッケージを選択し、右クリック（副ボタン）、New->Activity->EmptyActivityで以下のActivityを作成  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l0200.png)  
```
Lesson3ViewActivity
DirectXmlActivity
```

1. res->layout->activity_view_lesson3.xmlを開いて、Widgets->Plan TextViewを選択し、画面の真ん中くらいをクリック、「Componet Tree」のtextViewを選択し、「Properties」に設定する。  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l0300.png)   
```plan
text:「Lesson3」
textSize:「72」
```  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l0301.png)  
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
    tools:context=".Lesson3.Lesson3ViewActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Lesson3"
        android:id="@+id/textView2"
        android:textSize="72dp"
        android:layout_centerVertical="true"
        android:layout_centerHorizontal="true" />
</RelativeLayout>
```

1. res->layout->activity_direct_xml.xmlを開いて、Widgets->Buttonを選択し、画面の真ん中くらいをクリック、「Componet Tree」のButtonを選択し、「Properties」に設定する。
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l0400.png)  
```plan
id:「mv_l3_btn1」
onClick:「mvL3btn」
text:「DirectXml」
```  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l0500.png)  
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
    tools:context="com.example.zawa.android_lesson.Lesson3.DirectXmlActivity">

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="DirectXml"
        android:id="@+id/mv_l3_btn1"
        android:layout_centerVertical="true"
        android:layout_centerHorizontal="true"
        android:onClick="mvL3btn"
        android:nestedScrollingEnabled="false" />
</RelativeLayout>
```

1. MainActivity.javaにボタンに設定したonClickに対応したメソッドを作成し、Lesson3ViewActivityに遷移出来るようにする。
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l0600.png)  
```java
// 追加する
public void mvL3btn(View v){
    Intent intent = new Intent(getApplicationContext(), Lesson3ViewActivity.class);
    startActivity(intent);
}
```

1. res->layout->activity_main.xmlをTextで開いて、Buttonを追加
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l0700.png)  
```xml
    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Lesson3_DirectXml"
        android:id="@+id/mv_l3_Direct_xml_btn"
        android:onClick="mvDirectXmlBtn"
        android:layout_marginTop="52dp"
        android:layout_below="@+id/mv_l2_btn"
        android:layout_alignParentLeft="true"
        android:layout_alignParentStart="true" />
```

1. MainActivity.javaにボタンに設定したonClickに対応したメソッドを作成し、DirectXmlActivityに遷移出来るようにする。
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l0800.png)  
```java
import com.example.zawa.android_lesson.Lesson3.DirectXmlActivity;
```
```java
// 追加する
public void mvDirectXmlBtn(View v){
    Intent intent = new Intent(getApplicationContext(), DirectXmlActivity.class);
    startActivity(intent);
}
```  

1. 「▶︎」で実行　※エミュレータを閉じた場合は起動から

1. Congratulations！  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l0900.png)  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l1000.png)  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part1/l1100.png)  

#### [Lesson3_Part2へ](Lesson3_Part2)
