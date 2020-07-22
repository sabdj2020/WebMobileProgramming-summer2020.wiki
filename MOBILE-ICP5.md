Source Code: https://umkc.box.com/s/v8urrj1lzmbo4vm4ldxhf3ilkkqdegel 

### SQLite: 

1. Open the use case SQLite provided in the source code and understand how the control flows from source code to UI
2. Add the following functionality to the app: 
* deleting employee or employer details 
* Updating employee details 

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/codeemplyeexml.JPG)

```java
 // Update
    private void update() {
        String ln = binding.lastnameEditText.getText().toString();
        SQLiteDatabase db = new SampleDBSQLiteHelper(this).getWritableDatabase();
        ContentValues val = new ContentValues();
        val.put(SampleDBContract.Employee.COLUMN_FIRSTNAME, binding.firstnameEditText.getText().toString());
        val.put(SampleDBContract.Employee.COLUMN_JOB_DESCRIPTION, binding.jobDescEditText.getText().toString());
        val.put(SampleDBContract.Employee.COLUMN_EMPLOYER_ID,
                ((Cursor)binding.employerSpinner.getSelectedItem()).getInt(0));
        try {
            Calendar cal = Calendar.getInstance();
            cal.setTime((new SimpleDateFormat("dd/MM/yyyy")).parse(
                    binding.dobEditText.getText().toString()));
            long d = cal.getTimeInMillis();
            val.put(SampleDBContract.Employee.COLUMN_DATE_OF_BIRTH, d);
            cal.setTime((new SimpleDateFormat("dd/MM/yyyy")).parse(
                    binding.employedEditText.getText().toString()));
            d = cal.getTimeInMillis();
            val.put(SampleDBContract.Employee.COLUMN_EMPLOYED_DATE, d);
        }
        catch (Exception e) {
            Log.e(TAG, "Error", e);
            Toast.makeText(this, "Date wrong format", Toast.LENGTH_LONG).show();
            return;
        }
        String fil= SampleDBContract.Employee.COLUMN_LASTNAME+"='"+ln+"'";
        db.update(SampleDBContract.Employee.TABLE_NAME,val ,fil,null);
        Toast.makeText(this, "was Updated", Toast.LENGTH_LONG).show();
    }

```

```java
 // Delete Employee
    private void delete() {
        String ln = binding.lastnameEditText.getText().toString();
        SQLiteDatabase db = new SampleDBSQLiteHelper(this).getWritableDatabase();
        //fill this method to delete the row
        db.delete(SampleDBContract.Employee.TABLE_NAME, SampleDBContract.Employee.COLUMN_LASTNAME
                +"='"+ln+"'", null);
        Toast.makeText(this, "was Deleted", Toast.LENGTH_LONG).show();
    }
```

### OUTPUT
![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/out2.JPG)
![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/out3.JPG)
![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/out4.JPG)
![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/out5.JPG)
![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/out6.JPG)
![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/out7.JPG)


### Firebase: 
1. Open the use case 'Firebase' provided in source code and understand how the control flows from source code to UI 
2. Add ANY ONE OF THE following functionalities to the app: 
* Log out 


```java
 logout.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                FirebaseAuth.getInstance().signOut();
                finish();
            }
        });
```

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/firbase1.JPG)![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/firbase2.JPG)

![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/firbase3.JPG)![](https://github.com/sabdj2020/WebMobileProgramming-summer2020/blob/master/MOBILE-ICP5/Mobile_Lesson5/Mobile_Lesson5/Documentation/firbase4.JPG)