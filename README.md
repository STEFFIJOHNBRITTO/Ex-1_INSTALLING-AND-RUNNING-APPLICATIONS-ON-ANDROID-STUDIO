# Ex-1 DEVELOPING-A-BASIC-REGISTRATION-APPLICATION-ON-ANDROID-STUDIO
even_term_ii_2025-26

## NAME: Steffi J
## Register number: 212224220107

# Student Registration Application Using Android Studio

This experiment demonstrates the development of a basic Student Registration Application using Android Studio, Java, and XML.

## Aim
To develop a basic Student Registration Application in Android Studio using Java and XML to accept and display student details.


## Software Requirements
- Java JDK
- Android Studio
- Android SDK
- Android Virtual Device (AVD)
- Java Programming Language
- XML


## Step 1 – Create a New Android Project

1. Open Android Studio.
2. Select **New Project**.
3. Choose **Empty Views Activity**.
4. Enter the application name as StudentRegistration.
5. Select Java as the programming language.
6. Choose the minimum SDK version.
7. Click Finish to create the project.



## Step 2 – Design the User Interface (XML)

The user interface is designed using XML components.

### Components Used
- TextView – To display the heading and registration details.
- EditText – To enter student name, email, and phone number.
- RadioButton – To select gender.
- RadioGroup – To group the gender options.
- Button – To submit the registration details.
- ScrollView – To make the screen scrollable.


### XML Code

```
xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="20dp">

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Student Registration"
            android:textSize="25sp"
            android:textStyle="bold"
            android:gravity="center"
            android:padding="15dp" />

        <EditText
            android:id="@+id/name"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Enter Name"
            android:inputType="textPersonName" />

        <EditText
            android:id="@+id/email"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Enter Email"
            android:inputType="textEmailAddress" />

        <EditText
            android:id="@+id/phone"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="Enter Phone Number"
            android:inputType="phone" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Select Gender"
            android:textSize="18sp"
            android:paddingTop="12dp" />


        <RadioGroup
            android:id="@+id/genderGroup"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal">

            <RadioButton
                android:id="@+id/male"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Male" />

            <RadioButton
                android:id="@+id/female"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Female" />
        </RadioGroup>

        <Button
            android:id="@+id/register"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Register" />

        <TextView
            android:id="@+id/result"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textSize="17sp"
            android:padding="15dp" />

    </LinearLayout>
</ScrollView>
```




## Step 3 – Write Java Code

The Java code is used to retrieve the entered details, validate the input, and display the registration result.

### Java Code

```
java
package com.example.studentregistration;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.RadioGroup;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText name, email, phone;
    RadioGroup genderGroup;
    Button register;
    TextView result;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        name = findViewById(R.id.name);
        email = findViewById(R.id.email);
        phone = findViewById(R.id.phone);
        genderGroup = findViewById(R.id.genderGroup);
        register = findViewById(R.id.register);
        result = findViewById(R.id.result);

        register.setOnClickListener(v -> {

            String n = name.getText().toString();
            String e = email.getText().toString();
            String p = phone.getText().toString();

            int selected = genderGroup.getCheckedRadioButtonId();

            if (n.isEmpty() || e.isEmpty() || p.isEmpty()
                    || selected == -1) {

                Toast.makeText(MainActivity.this,
                        "Please fill all details",
                        Toast.LENGTH_SHORT).show();

            } else {

                String gender;

                if (selected == R.id.male) {
                    gender = "Male";
                } else {
                    gender = "Female";
                }

                result.setText(
                        "Registration Successful!\n\n" +
                        "Name: " + n + "\n" +
                        "Email: " + e + "\n" +
                        "Phone: " + p + "\n" +
                        "Gender: " + gender
                );
            }
        });
    }
}
```

## Step 4 – Run the Application

1. Open the Student Details project.
2. Select the configured Android Emulator.
3. Click the **Run ▶** button in Android Studio.
4. Wait for the application to build and launch.
5. Verify that the Student Details screen appears.
6. Click the button to display the student information.

---

## Output

The application displays the heading **STUDENT DETAILS** and a button. When the button is clicked, the following details appear:

The button text changes to **Details Revealed**.
<img width="1912" height="1131" alt="image" src="https://github.com/user-attachments/assets/4fc056c6-e3c3-4b34-b4b1-39f5ed784366" />



## Result

Thus, the Student Details application was successfully created and executed using Android Studio, and the student information was displayed by clicking the button.

