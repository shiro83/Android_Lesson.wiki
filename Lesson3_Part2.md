### いろいろなonClickイベント

---
#### 3.“OnClickListener”をimplementsして、onClickメソッドを定義する
1. Lesson3パッケージを選択し、右クリック（副ボタン）、New->Activity->EmptyActivityで以下のActivityを作成  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part2/l0100.png)  
```
ImplementsListenerActivity
```

1. res->layout->activity_implements_listener.xmlを開いて、Widgets->Buttonを選択し、画面の真ん中くらいをクリック、「Componet Tree」のButtonを選択し、「Properties」に設定する。 ※OnClickはなし
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part2/l0200.png)  
```plan
id:「mv_l3_btn2」
text:「ImplementsListener」
```  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part2/l0300.png)  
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
    tools:context="com.example.zawa.android_lesson.Lesson3.ImplementsListenerActivity">

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="ImplementsListener"
        android:id="@+id/mv_l3_btn2"
        android:layout_centerVertical="true"
        android:layout_centerHorizontal="true" />
</RelativeLayout>
```

1. ImplementsListenerActivity.javaにView.OnClickListenerインターフェースを実装する（`implements View.OnClickListener`）、`onCreate`メソッドにコールバック関数の設定、インターフェースの`onClick`を実装し、Lesson3ViewActivityに遷移出来るようにする。
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part2/l0301.png)  
```java
import android.content.Intent;
import android.view.View;
import android.widget.Button;
```
```java
public class ImplementsListenerActivity extends AppCompatActivity implements View.OnClickListener {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_implements_listener);

        // 追加

        // activity_implements_listener.xmlに作成したボタンをIDを元に取得する。
        Button btn = (Button) findViewById(R.id.mv_l3_btn2);

        // 取れなかった場合終了
        if(btn == null) {
            return;
        }
        // 自分自身をコールバック関数を設定する
        btn.setOnClickListener(this);

        // ここまで
    }

    // 追加
    @Override
    public void onClick(View v) {
        //　Lesson3ViewActivityに移動
        Intent intent = new Intent(getApplicationContext(), Lesson3ViewActivity.class);
        startActivity(intent);
    }
    // ここまで
}
```

1. res->layout->activity_main.xmlをTextで開いて、Buttonを追加
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part2/l0400.png)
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

1. MainActivity.javaにボタンに設定したonClickに対応したメソッドを作成し、DirectXmlActivityに遷移出来るようにする。
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part2/l0500.png)  
```java
import com.example.zawa.android_lesson.Lesson3.ImplementsListenerActivity;
```
```java
// 追加する
public void mvImplementsListenerBtn(View v){
    Intent intent = new Intent(getApplicationContext(), ImplementsListenerActivity.class);
    startActivity(intent);
}
```  

1. 「▶︎」で実行　※エミュレータを閉じた場合は起動から

1. Congratulations！  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part2/l0600.png)  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part2/l0700.png)  
![](https://raw.githubusercontent.com/wiki/shiro83/Android_Lesson/wiki_image/Lesson3/Part2/l0800.png)  

#### [Lesson3_Part4へ](Lesson3_Part3)

AddListenerActivity
OriginOnClickActivity
