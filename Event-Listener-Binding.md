### onClick
```java
@ContentView(R.layout.activity_main)
public class MainActivity extends BaseActivity {

    @Override
    protected void onContentViewCreated() {
        // Access view without initialization using findViewById()
        title.setText("Send message:");
    }

    @OnClick(R.id.btn_login)
    public void doLogin() {
        // Do something upon clicking login button
    }
}
```