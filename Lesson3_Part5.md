### いろいろなonClickイベント

---
#### 3.“OnClickListener”をimplementsして、onClickメソッドを定義する
1. Lesson3パッケージを選択し、右クリック（副ボタン）、New->Activity->EmptyActivityで以下のActivityを作成  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part5/l0100.png)  
```
MakeClassActivity
```

1. res->layout->activity_variable_listener.xmlを開いて、Widgets->Buttonを選択し、画面の真ん中くらいをクリック、「Componet Tree」のButtonを選択し、「Properties」に設定する。 ※OnClickはなし
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part5/l0200.png)  
```plan
id:「mv_l3_btn5」
text:「MakeClass」
```  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part5/l0300.png)  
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
    tools:context=".Lesson3.MakeClassActivity">

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="MakeClass"
        android:id="@+id/mv_l3_btn5"
        android:layout_centerVertical="true"
        android:layout_centerHorizontal="true" />
</RelativeLayout>
```

1. MakeClassActivity.javaにL3ViewListenerクラスを定義し、ボタンに設定することで、Lesson3ViewActivityに遷移出来るようにする。
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part5/l0400.png)  

```java
package com.example.zawa.android_lesson.Lesson3;

import android.content.Intent;
import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.view.View;
import android.widget.Button;

import com.example.zawa.android_lesson.R;

public class MakeClassActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_make_class);

        // 追加

        // activity_make_class.xmlに作成したボタンをIDを元に取得する。
        Button btn = (Button) findViewById(R.id.mv_l3_btn5);

        // 取れなかった場合終了
        if(btn == null) {
            return;
        }

        btn.setOnClickListener(new L3ViewListener());

        // ここまで
    }

    // 追加
    private class L3ViewListener implements View.OnClickListener {
        @Override
        public void onClick(View v) {
            //　Lesson3ViewActivityに移動
            Intent intent = new Intent(getApplicationContext(), Lesson3ViewActivity.class);
            startActivity(intent);
        }
    }
    // ここまで
}
```

1. res->layout->activity_main.xmlをTextで開いて、Buttonを追加
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part5/l0500.png)
```xml
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Lesson3_ImplementsListener"
    android:id="@+id/mv_l3_implements_listener_btn"
    android:onClick="mvImplementsListenerBtn"
    android:layout_below="@+id/mv_l3_make_inner_btn"
    android:layout_alignParentBottom="true"
    android:layout_alignRight="@+id/mv_l2_btn"
    android:layout_alignEnd="@+id/mv_l2_btn" />
```

1. MainActivity.javaにボタンに設定したonClickに対応したメソッドを作成し、MakeClassActivityに遷移出来るようにする。
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part5/l0600.png)  
```java
import com.example.zawa.android_lesson.Lesson3.MakeClassActivity;
```
```java
// 追加する
public void mvMakeClassBtn(View v){
    Intent intent = new Intent(getApplicationContext(), MakeClassActivity.class);
    startActivity(intent);
}
```  

1. 「▶︎」で実行　※エミュレータを閉じた場合は起動から

1. Congratulations！  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part5/l0700.png)  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part5/l0800.png)  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part5/l0900.png)  

#### [Lesson4へ](Lesson4)
