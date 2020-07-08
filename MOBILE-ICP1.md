### Tasks:
1. Creating a new Android application 
2. Selecting the SDK, type of device to deploy the application Device Type: Phone and Tablet and API: Latest one 
3. Select blank activity 
4. Do not forget to add internet permission in AndroidManifest.xml file to enable internet access in device/emulator (this will help you for social login in the future assignment) <br>

### Main page "Login page"

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP1/Documentation/code1.JPG)

```java
package com.example.applogin;

import androidx.appcompat.app.AppCompatActivity;

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity {

    private EditText username;
    private EditText password;
    private Button login;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        username = findViewById(R.id.userid);
        password = findViewById(R.id.pwdid);
        login = findViewById(R.id.btnid);

        login.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {

                String userinput = username.getText().toString();
                String pwdinput = password.getText().toString();

                if (userinput.isEmpty() || pwdinput.isEmpty()) {
                    Toast.makeText(MainActivity.this, "details not given", Toast.LENGTH_SHORT).show();
                } else {
                    if (userinput.equals("sabrina") && pwdinput.equals("123")) {
                        Toast.makeText(MainActivity.this, "login successfully", Toast.LENGTH_SHORT).show();
                        //go to user page
                        Intent intent = new Intent(MainActivity.this, HomePage.class );
                        startActivity(intent);
                    } else {
                        Toast.makeText(MainActivity.this, "login not successfull", Toast.LENGTH_SHORT).show();
                    }

                }
            }
            });
    }
    }


```
### Home page


![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP1/Documentation/code2.JPG)


```java
package com.example.applogin;

import androidx.appcompat.app.AppCompatActivity;

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.Toast;

public class HomePage extends AppCompatActivity {
    private Button logout;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_home_page);
        logout = findViewById(R.id.logout);

        logout.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent redirect_tomain = new Intent(HomePage.this,MainActivity.class );
                startActivity(redirect_tomain);
            }


        });
    }
}


```

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP1/Documentation/code-permis.JPG)
### OUTPUT
![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP1/Documentation/output1.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP1/Documentation/output2.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP1/Documentation/output3.JPG)

