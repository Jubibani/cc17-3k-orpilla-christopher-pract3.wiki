I remember our instructor saying`“madali lang yan, generate from random 1 to 6 lng yan”` .  he gave the answer partial answer, now to answer the remaining part is to figure out the implementation.

> What a Chad.
> 

---

### Utilizing XML

- first, we need our layout folder inside our app folder. if we don’t have it in our folder, then we have to create it in this hierarchy.

![image](https://github.com/user-attachments/assets/625f54eb-51bc-43c2-a69f-d22a89345bea)


### Testing

- to start, let’s create a button that generates a number from 1 to 6 and it will be displayed as a text:
    
    
![image](https://github.com/user-attachments/assets/5b8b4c9a-ae12-460e-b525-e31eb1611961)

    

### Testing Functionality

1. **Add Click Listener to the Button**:

- You need to set up a click listener for the button so that when it is pressed, it triggers the random number generation and updates the `TextView`.

2. **Implement Random Number Generation**:

- Generate random numbers and update the `TextView` with these numbers. For the slot effect, you'll need to repeatedly change the numbers rapidly before stopping at a final random number.

3. **Update the TextView**:

- Display the randomly generated number in the `TextView`.

```kotlin
package com.example.diceroller

import android.os.Bundle
import android.os.Handler
import android.os.Looper
import androidx.activity.ComponentActivity
import android.widget.Button
import android.widget.TextView
import kotlin.random.Random

class MainActivity : ComponentActivity() {
    private lateinit var button: Button
    private lateinit var textView: TextView
    private val handler = Handler(Looper.getMainLooper())
    private var isRunning = false

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        button = findViewById(R.id.button)
        textView = findViewById(R.id.textView)

        button.setOnClickListener {
            if (!isRunning) {
                startSlotMachine()
            }
        }
    }

    private fun startSlotMachine() {
        isRunning = true
        val duration = 1000L // Duration for the slot effect
        val interval = 50L // Interval between number changes
        var elapsedTime = 0L

        val runnable = object : Runnable {
            override fun run() {
                if (elapsedTime < duration) {
                    val randomNumber = Random.nextInt(1, 7) // Generate a random number between 1 and 6
                    textView.text = randomNumber.toString()
                    handler.postDelayed(this, interval)
                    elapsedTime += interval
                } else {
                    val finalNumber = Random.nextInt(1, 7)
                    textView.text = finalNumber.toString()
                    isRunning = false
                }
            }
        }

        handler.post(runnable)
    }
}

```

## It works!

![image](https://github.com/user-attachments/assets/eced1975-887e-4f35-a23b-3956c3aeae62)


- We can generate random numbers from 1 to 6 with a push of the `roll` button, displaying the result in a `TextView`.

---

### But those `numbers` should be in the form of a `dice` !

![image](https://github.com/user-attachments/assets/67bba755-078b-4bfa-acf2-d86399542cf6)


we do have our our files here which was provided in the activity, and has already been extracted.

link: https://ucbcfedu-my.sharepoint.com/:u:/g/personal/jjcpacalso_uc-bcf_edu_ph/EbZxP-hUKzFOuZqq-HoivIkBYc3SbpXqi6gFK7eNzVHvOA?e=HRUUqI

![image](https://github.com/user-attachments/assets/85f9a5c7-1cf0-4d77-8424-5448b3e332a3)


- however, if we open this, its actually an XML file:
    
    ```kotlin
    <!-- 
      ~ Copyright 2022, The Android Open Source Project
      ~
      ~ Licensed under the Apache License, Version 2.0 (the "License");
      ~ you may not use this file except in compliance with the License.
      ~ You may obtain a copy of the License at
      ~
      ~     http://www.apache.org/licenses/LICENSE-2.0
      ~
      ~ Unless required by applicable law or agreed to in writing, software
      ~ distributed under the License is distributed on an "AS IS" BASIS,
      ~ WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
      ~ See the License for the specific language governing permissions and
      ~ limitations under the License.
       -->
    <vector xmlns:android="http://schemas.android.com/apk/res/android" android:width="200dp" android:height="250dp" android:viewportWidth="800" android:viewportHeight="1000">
    <path android:fillAlpha="0.5" android:fillColor="#C5C4C4" android:pathData="M740.8,635.42c-68.27,90.47 -249.77,201.76 -316,240.63a50.7,50.7 0,0 1,-49.93 0.81c-64.19,-35 -234.09,-133.88 -315.65,-242a14.69,14.69 0,0 1,-0.12 -17.49c77.58,-106.29 159.67,-258.89 341.06,-258.89 182,0 242.19,139.08 340.27,258.88A14.62,14.62 0,0 1,740.8 635.42Z" android:strokeAlpha="0.5"/>
    <path android:fillColor="#AA93AE" android:pathData="M704.9,630l-294.29,191.06l0,-340.85l294.29,-191.06l0,340.85z"/>
    <path android:fillColor="#C0A4C5" android:pathData="M97.59,630l294.29,191.06l0,-340.85l-294.29,-191.06l0,340.85z"/>
    <path android:fillColor="#E1BEE7" android:pathData="M400.14,464.73l-293.19,-191.45l293.19,-156.31l295.39,156.31l-295.39,191.45z"/>
    <path android:fillColor="#E2D3E4" android:pathData="M106.95,273.28l-9.36,15.87l294.29,191.06l8.26,-15.48l-293.19,-191.45z"/>
    <path android:fillColor="#E2D3E4" android:pathData="M695.53,273.28l9.37,15.87l-294.29,191.06l-10.47,-15.48l295.39,-191.45z"/>
    <path android:fillColor="#E2D3E4" android:pathData="M391.88,480.21h18.73v340.85h-18.73z"/>
    <path android:fillColor="#E7DCE8" android:pathData="M400.14,464.73l-8.26,15.48l18.73,0l-10.47,-15.48z"/>
    <path android:fillColor="#000000" android:pathData="M397.45,297.62a16.9,28.71 97.07,1 0,4.16 -33.54a16.9,28.71 97.07,1 0,-4.16 33.54z"/>
    <path android:fillColor="#000000" android:pathData="M297.17,539.02a30.12,16.11 53.82,1 0,26.01 -19.02a30.12,16.11 53.82,1 0,-26.01 19.02z"/>
    <path android:fillColor="#000000" android:pathData="M161.96,588.24a30.12,16.11 53.82,1 0,26.01 -19.02a30.12,16.11 53.82,1 0,-26.01 19.02z"/>
    <path android:fillColor="#000000" android:pathData="M551.15,579.45a30.12,16.11 126.18,1 0,35.56 -48.62a30.12,16.11 126.18,1 0,-35.56 48.62z"/>
    <path android:fillColor="#000000" android:pathData="M469.12,549.58a30.12,16.11 126.18,1 0,35.56 -48.62a30.12,16.11 126.18,1 0,-35.56 48.62z"/>
    <path android:fillColor="#000000" android:pathData="M633.17,609.29a30.12,16.11 126.18,1 0,35.56 -48.62a30.12,16.11 126.18,1 0,-35.56 48.62z"/>
    </vector>
    ```
    

### What are these?

- are used to define scalable images in Android. These are ideal for icons and other small images that need to scale without losing quality. They are commonly placed in the res/drawable folder.
- are used for scalable images and can be referenced in both XML layouts and programmatically.

### How do we use it then?

place the extracted scalable dices in our project. 

- copy from the extracted folder then paste it on the `drawable` folder:
    
  
![image](https://github.com/user-attachments/assets/df8f2ff1-9733-4a0b-acac-bd4fb2f21ba7)

    

Since we had extracted our dices. instead of displaying it as numbers, we have to display it with the face of the dices. therefore we have to change our UI in our `palette` on the xml file and the code respectively.

![image](https://github.com/user-attachments/assets/506907e2-c25b-4b32-b6fc-1f63f19d46f8)


i chose the `dice_1.xml` as my default face:

![image](https://github.com/user-attachments/assets/a48cbae8-600d-4603-8b5b-7c94679dfc57)


once the `TextView` has been placed with the dice_1.xml as the default face has been set, errors will come greet us, as we have not update our code:

![image](https://github.com/user-attachments/assets/b483b647-6e20-4d85-878d-2df74f811738)


### Referencing each Dice

- we have to take note of our `ImageView` :
    
    ```kotlin
        <ImageView
            android:id="@+id/imageView"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:layout_constraintBottom_toTopOf="@+id/button"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            app:srcCompat="@drawable/dice_1" />
    ```
    
    the id this `ImageView` is : `android:id="@+id/imageView"` .
    
    - `android:id="@+id/imageView"` sets the ID for this `ImageView`, which you will use to reference it in your Kotlin code.
    - `app:srcCompat="@drawable/dice_1"` sets the default image for the `ImageView`
    
- we import our `ImageView` :
    
    ```kotlin
    import android.widget.ImageView
    ```
    
- then create a variable and and assign the imported `ImageView` :
    - Declare a `lateinit` variable to hold a reference to the `ImageView`:
    
    ```kotlin
    private lateinit var imageView: ImageView
    ```
    
    - essentially, `lateinit` helps avoid potential issues and makes your code cleaner. **just google it my guy.**
- then on the `onCreate()` , we use our initialized variable `imageView` to assign the Id of our `ImageView` from our `activity_main.xml:`
    
    ```kotlin
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    
        // Initialize the ImageView
        imageView = findViewById(R.id.imageView)
    
        // Set the default image for the ImageView (if needed)
        imageView.setImageResource(R.drawable.dice_1) 
    
        // Other initializations
        button = findViewById(R.id.button)
        button.setOnClickListener {
            if (!isRunning) {
                startSlotMachine()
            }
        }
    }
    ```
    

### Full Code:

```kotlin
package com.example.diceroller

import android.annotation.SuppressLint
import android.os.Bundle
import android.os.Handler
import android.os.Looper
import androidx.activity.ComponentActivity
import android.widget.Button
import android.widget.ImageView
import kotlin.random.Random

class MainActivity : ComponentActivity() {
    private lateinit var button: Button
    private lateinit var imageView: ImageView
    private val handler = Handler(Looper.getMainLooper())
    private var isRunning = false

    @SuppressLint("MissingInflatedId")
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        button = findViewById(R.id.button)
        imageView = findViewById(R.id.imageView) // Updated to reference ImageView

        //the default dice face
        imageView.setImageResource(R.drawable.dice_1)

        button.setOnClickListener {
            if (!isRunning) {
                startSlotMachine()
            }
        }
    }

    private fun startSlotMachine() {
        isRunning = true
        val duration = 1000L // Duration for the slot effect
        val interval = 50L // Interval between number changes
        var elapsedTime = 0L

        val runnable = object : Runnable {
            override fun run() {
                if (elapsedTime < duration) {
                    val randomNumber = Random.nextInt(1, 7) // Generate a random number between 1 and 6
                    // Set the ImageView source to a random dice face drawable
                    imageView.setImageResource(getDiceDrawableId(randomNumber))
                    handler.postDelayed(this, interval)
                    elapsedTime += interval
                } else {
                    val finalNumber = Random.nextInt(1, 7)
                    // Set the ImageView source to the final dice face drawable
                    imageView.setImageResource(getDiceDrawableId(finalNumber))
                    isRunning = false
                }
            }
        }

        handler.post(runnable)
    }

    // Function to get the drawable resource ID for the dice face
    private fun getDiceDrawableId(face: Int): Int {
        return when (face) {
            1 -> R.drawable.dice_1
            2 -> R.drawable.dice_2
            3 -> R.drawable.dice_3
            4 -> R.drawable.dice_4
            5 -> R.drawable.dice_5
            6 -> R.drawable.dice_6
            else -> R.drawable.dice_1 // my Default face of dice
        }
    }
}

```
## Final Output:
![image](https://github.com/user-attachments/assets/005dd831-5048-4244-9359-32de5ed58a7d)
