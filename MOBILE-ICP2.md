Source Code: https://umkc.box.com/s/ozrztfw97yhvtf549cdlihjsjbhj3n2a 

* make suitable changes for pizza ordering app!.  
* Add two more options for the toppings. 
* Create the 'ORDER' and 'SUMMARY' buttons beside to each other. 
* When clicked on 'SUMMARY' button, the summary should display in a new activity in a List View 
* When clicked on 'GO TO ORDER' button, the screen should navigate back to order screen 
* When clicked on 'ORDER' button, an option to send an email with the summary of the order should be displayed  

### OUTPUT

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/out1.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/out2.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/out3.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/out4.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/out5.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/out6.JPG)


### CODE

### Main page

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/CODE1.JPG)
```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">
    
    
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:id="@+id/activity">

        <EditText
            android:id="@+id/userid"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="15dp"
            android:hint="What is your name" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="15dp"
            android:layout_marginLeft="20dp"
            android:id="@+id/topping"
            android:text="Topping"/>

        <CheckBox

            android:id="@+id/Olivesid"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:layout_marginLeft="20dp"
            android:paddingLeft="1dp"
            android:text="Olives"
            android:textColor="@android:color/black"
            android:textSize="20sp" />

        <CheckBox

            android:id="@+id/tomid"
            android:layout_width="354dp"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:layout_marginLeft="20dp"
            android:text="Tomatoes"
            android:textColor="@android:color/black"
            android:textSize="20sp" />

        <CheckBox

            android:id="@+id/Pineappleid"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:layout_marginLeft="20dp"
            android:text="Pineapple"
            android:textColor="@android:color/black"
            android:textSize="20sp"/>

        <CheckBox

            android:id="@+id/Onionsid"
            android:layout_width="197dp"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:layout_marginLeft="20dp"
            android:layout_marginBottom="16sp"
            android:paddingLeft="1dp"
            android:text="Onions"
            android:textColor="@android:color/black"
            android:textSize="20sp" />



        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="10dp"
            android:id="@+id/qty"
            android:text="QUANTITY"
            android:textColor="@android:color/black"
            android:textStyle="bold"/>

        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal">

            <Button
                android:layout_width="48dp"
                android:layout_height="48dp"
                android:layout_marginRight="8dp"
                android:layout_marginTop="10dp"
                android:layout_marginLeft="20dp"
                android:text="-"
                android:textStyle="bold"
                android:onClick="decrement"
                />

            <TextView

                android:id="@+id/quantity_text_view"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginTop="10dp"
                android:layout_marginLeft="20dp"
                android:layout_marginRight="8dp"
                android:text="0"
                android:textColor="#000000" />

            <Button
                android:layout_width="48dp"
                android:layout_height="48dp"
                android:layout_marginTop="10dp"
                android:layout_marginLeft="20dp"
                android:text="+"
                android:textStyle="bold"
                android:onClick="increment"
                />

        </LinearLayout>


        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal">
            <Button
                android:id="@+id/order"
                android:layout_width="150dp"
                android:layout_height="48dp"
                android:layout_marginTop="30dp"
                android:layout_marginLeft="20dp"
                android:text="Order"
                android:background="@color/colorPrimary"/>

            <Button
                android:id="@+id/summary"
                android:layout_width="150dp"
                android:layout_height="48dp"
                android:layout_marginTop="30dp"
                android:layout_marginLeft="20dp"
                android:text="Summary"
                android:background="@color/colorAccent"/>

        </LinearLayout>

    </LinearLayout>
</ScrollView>
```

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/code2.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/code3.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/code4.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/code5.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/code6.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/code7.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/code8.JPG)

### ORDER PAGE

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/codeorder1.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/codeorder2.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/codeorder3.JPG)

### SUMMARY PAGE

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/codesummary1.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/codesummary2.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP2/Documentation/codesummary3.JPG)


