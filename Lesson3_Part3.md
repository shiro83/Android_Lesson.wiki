### いろいろなonClickイベント

---
#### 2.インナークラスを作る
1. Lesson3パッケージを選択し、右クリック（副ボタン）、New->Activity->EmptyActivityで以下のActivityを作成  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part3/l0100.png)  
```
MakeInnerActivity
```

1. res->layout->activity_make_inner.xmlを開いて、Widgets->Buttonを選択し、画面の真ん中くらいをクリック、「Componet Tree」のButtonを選択し、「Properties」に設定する。 ※OnClickはなし
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part3/l0200.png)  
```plan
id:「mv_l3_btn2」
text:「MakeInner」
```  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part3/l0300.png)  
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
    tools:context="com.example.zawa.android_lesson.Lesson3.MakeInnerActivity">

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="MakeInner"
        android:id="@+id/mv_l3_btn2"
        android:layout_centerVertical="true"
        android:layout_centerHorizontal="true" />
</RelativeLayout>
```

1. MakeInnerActivity.javaの`onCreate`メソッドに以下を追加し、Lesson3ViewActivityに遷移出来るようにする。
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part3/l0400.png)  
```java
import android.content.Intent;
import android.view.View;
import android.widget.Button;
```
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_make_inner);

    // 追加

    // activity_make_inner.xmlに作成したボタンをIDを元に取得する。
    Button btn = (Button) findViewById(R.id.mv_l3_btn3);

    // 取れなかった場合終了
    if(btn == null) {
        return;
    }

    // 取得したボタンにコールバック関数を設定する（OnClickListener）
    btn.setOnClickListener(new View.OnClickListener(){

        // ボタンが押された時に動作する
        public void onClick(View view){

            //　Lesson3ViewActivityに移動
            Intent intent = new Intent(getApplicationContext(), Lesson3ViewActivity.class);
            startActivity(intent);
        }
    });
}
```

1. res->layout->activity_main.xmlをTextで開いて、Buttonを追加
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part3/l0500.png)
```xml
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Lesson3_MakeInner"
    android:id="@+id/mv_l3_make_inner_btn"
    android:onClick="mvMakeInnerBtn"
    android:layout_below="@+id/mv_l3_Direct_xml_btn"
    android:layout_alignParentLeft="true"
    android:layout_alignParentStart="true"
    android:layout_marginTop="31dp" />
```

1. MainActivity.javaにボタンに設定したonClickに対応したメソッドを作成し、DirectXmlActivityに遷移出来るようにする。
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part3/l0600.png)  
```java
import com.example.zawa.android_lesson.Lesson3.MakeInnerActivity;
```
```java
// 追加する
public void mvMakeInnerBtn(View v){
    Intent intent = new Intent(getApplicationContext(), MakeInnerActivity.class);
    startActivity(intent);
}
```  

1. 「▶︎」で実行　※エミュレータを閉じた場合は起動から

1. Congratulations！  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part3/l0700.png)  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part3/l0800.png)  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part3/l0900.png)  

#### [Lesson3_Part4へ](Lesson3_Part4)
