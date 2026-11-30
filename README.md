# ENERGY-CONSUMPTION-CALCULATOR-ANDROID-APPLICATION
To design and develop an Energy Consumption Calculator Android application using Android Studio that calculates electrical energy consumption in kilowatt-hours (kWh) 

# AIM
To design and develop an Energy Consumption Calculator Android application using Android Studio that calculates electrical energy consumption in kilowatt-hours (kWh) and estimates electricity charges based on the power rating of electrical appliances and their daily usage hours.

# SOFTWARE REQUIREMENTS
•	Android Studio
•	Java Programming Language
•	XML Layout Editor
•	Android Emulator or Android Mobile
•	Android SDK

# THEORY
Android Studio is an Integrated Development Environment (IDE) used to develop Android applications using Java and XML.
An Energy Consumption Calculator is an application used to estimate the electrical energy consumed by household electrical appliances. It helps users understand their electricity usage and calculate the approximate electricity cost.
The application uses the following Android UI components:
•	EditText: To enter appliance power rating, daily usage hours and number of days.
•	Button: To initiate the energy consumption calculation.
•	TextView: To display energy consumption and estimated electricity charges.
•	LinearLayout: To arrange the user interface components.
•	ScrollView: To enable scrolling through the application interface.
The electrical energy consumption is calculated using the formula:
Energy Consumption (kWh) = (Power Rating (W) × Usage Hours per Day × Number of Days) / 1000
The estimated electricity cost is calculated using:
Electricity Cost = Energy Consumption (kWh) × Cost per Unit
Java event-handling methods are used to process the input values and perform the energy consumption calculations.

# PROCEDURE
1.	Open Android Studio.
2.	Select New Project and choose Empty Views Activity.
3.	Enter the project name as EnergyConsumptionCalculator.
4.	Select Java as the programming language.
5.	Design the user interface using the XML Layout Editor.
6.	Add EditText fields to enter appliance power rating, daily usage hours, number of days and electricity tariff per unit.
7.	Add a Button to calculate energy consumption.
8.	Add TextViews to display energy consumption and estimated electricity cost.
9.	Open MainActivity.java and write the Java program to perform the calculations.
10.	Use setOnClickListener() to handle the Calculate button event.
11.	Convert the entered values into numerical data types.
12.	Calculate energy consumption using the appropriate mathematical formula.
13.	Calculate the estimated electricity cost based on the tariff per unit.
14.	Display the calculated energy consumption and electricity cost.
15.	Execute the application using an Android Emulator or physical Android device.
16.	Enter appliance details and verify the calculated results.

# ALGORITHM
1.	Start the application.
2.	Initialize the Android user interface components.
3.	Accept the appliance power rating in watts.
4.	Accept the daily usage hours.
5.	Accept the number of days.
6.	Accept the electricity tariff per unit.
7.	Click the Calculate button.
8.	Calculate energy consumption using the formula:
Energy = (Power × Usage Hours × Number of Days) / 1000
9.	Calculate electricity cost using:
Cost = Energy Consumption × Tariff per Unit
10.	Display the energy consumption in kWh.
11.	Display the estimated electricity cost.
12.	Stop.

# PROGRAM

MainActivity.kt

{ package com.example.simplecalc // keep the package name Android Studio generated

import android.os.Bundle import android.widget.Button import android.widget.EditText import android.widget.TextView import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)

    val n1 = findViewById<EditText>(R.id.num1)
    val n2 = findViewById<EditText>(R.id.num2)
    val result = findViewById<TextView>(R.id.result)

    fun calculate(op: Char) {
        val a = n1.text.toString().toDoubleOrNull()
        val b = n2.text.toString().toDoubleOrNull()
        if (a == null || b == null) {
            result.text = "Enter both numbers"
            return
        }
        val answer = when (op) {
            '+' -> a + b
            '-' -> a - b
            '*' -> a * b
            else -> {
                if (b == 0.0) { result.text = "Cannot divide by 0"; return }
                a / b
            }
        }
        result.text = "Result: $answer"
    }

    findViewById<Button>(R.id.btnAdd).setOnClickListener { calculate('+') }
    findViewById<Button>(R.id.btnSub).setOnClickListener { calculate('-') }
    findViewById<Button>(R.id.btnMul).setOnClickListener { calculate('*') }
    findViewById<Button>(R.id.btnDiv).setOnClickListener { calculate('/') }
}
}

}
# EXPECTED OUTPUT
ENERGY CONSUMPTION CALCULATOR

# APPLICATION FEATURES

User-friendly graphical interface.

Accepts electrical appliance power ratings.

Calculates energy consumption in kWh.

Estimates electricity charges based on tariff per unit.

Supports different daily usage hours and billing periods.

Displays calculated energy consumption and estimated cost.

Helps users understand and monitor household electricity usage.

# RESULT

Thus, the Energy Consumption Calculator Android application was successfully designed and developed using Android Studio with Java and XML. The application calculates electrical energy consumption in kilowatt-hours and estimates electricity charges based on appliance power rating, usage duration and electricity tariff.

# CONCLUSION

The experiment provides practical knowledge of Android application development, XML-based user interface design, Java programming, event handling and implementation of electrical energy consumption calculations using Android Studio.
