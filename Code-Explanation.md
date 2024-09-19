# `MainActivity.Kt`

```kotlin

package com.example.diceroller

```

- **Package Declaration**: Specifies the package name of the application.

```kotlin

import android.annotation.SuppressLint
import android.os.Bundle
import android.os.Handler
import android.os.Looper
import androidx.activity.ComponentActivity
import android.widget.Button
import android.widget.ImageView
import kotlin.random.Random

```

- **Imports**: Imports necessary classes and functions:
    - `SuppressLint` for suppressing lint warnings.
    - `Bundle` for passing data between activities.
    - `Handler` and `Looper` for managing threads and timing.
    - `ComponentActivity` as the base class for activities.
    - `Button` and `ImageView` for UI components.
    - `Random` for generating random numbers.

```kotlin

class MainActivity : ComponentActivity() {

```

- **MainActivity Class**: Defines the main activity that extends `ComponentActivity`.

```kotlin

    private lateinit var button: Button
    private lateinit var imageView: ImageView
    private val handler = Handler(Looper.getMainLooper())
    private var isRunning = false

```

- **Properties**:
    - `button` and `imageView`: Late-initialized properties for `Button` and `ImageView` UI elements.
    - `handler`: A `Handler` instance for scheduling tasks on the main thread.
    - `isRunning`: A flag to prevent multiple concurrent animations.

```kotlin

    @SuppressLint("MissingInflatedId")
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

```

- **`onCreate` Method**: Called when the activity is first created.
    - `@SuppressLint("MissingInflatedId")`: Suppresses warnings about missing view IDs.
    - `setContentView(R.layout.activity_main)`: Sets the layout for this activity.

```kotlin

        button = findViewById(R.id.button)
        imageView = findViewById(R.id.imageView) // Updated to reference ImageView

```

- **Find Views**:
    - `findViewById`: Links the `button` and `imageView` properties to their respective UI elements in the layout XML.

```kotlin

        imageView.setImageResource(R.drawable.dice_1)

```

- **Set Default Image**: Sets the initial image resource for the `ImageView` to `dice_1`.

```kotlin

        button.setOnClickListener {
            if (!isRunning) {
                startSlotMachine()
            }
        }
    }

```

- **Button Click Listener**:
    - Checks if an animation is already running.
    - Calls `startSlotMachine()` if `isRunning` is `false`.

```kotlin

    private fun startSlotMachine() {
        isRunning = true
        val duration = 1000L // Duration for the slot effect
        val interval = 50L // Interval between number changes
        var elapsedTime = 0L

```

- **`startSlotMachine` Method**:
    - Sets `isRunning` to `true` to prevent multiple animations.
    - Defines the `duration` of the effect and `interval` for updates.
    - Initializes `elapsedTime`.

```kotlin

        val runnable = object : Runnable {
            override fun run() {
                if (elapsedTime < duration) {
                    val randomNumber = Random.nextInt(1, 7) // Generate a random number between 1 and 6
                    imageView.setImageResource(getDiceDrawableId(randomNumber))
                    handler.postDelayed(this, interval)
                    elapsedTime += interval
                } else {
                    val finalNumber = Random.nextInt(1, 7)
                    imageView.setImageResource(getDiceDrawableId(finalNumber))
                    isRunning = false
                }
            }
        }

```

- **Runnable Object**:
    - Contains the logic to update the `ImageView` with random dice faces.
    - Uses `handler.postDelayed` to repeatedly execute `run()` until `duration` is reached.

```kotlin

        handler.post(runnable)
    }

```

- **Start Runnable**: Posts the `runnable` to the `Handler` to begin execution.

```kotlin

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

- **`getDiceDrawableId` Method**:
    - Returns the drawable resource ID for the dice face based on the provided number.

---

# `activity_main.xml`

```xml

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent" >

```

- **XML Declaration**: Specifies the XML version and encoding.
- **ConstraintLayout**: The root layout of the activity.

```xml

    <Button
        android:id="@+id/button"
        android:layout_width="184dp"
        android:layout_height="76dp"
        android:layout_marginBottom="148dp"
        android:text="Roll"
        android:textSize="20sp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.497"
        app:layout_constraintStart_toStartOf="parent"
        tools:ignore="MissingConstraints" />

```

- **Button**: Defines a button with an ID `button`, layout constraints, text, and text size.

```xml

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

- **ImageView**: Defines an `ImageView` with an ID `imageView`, layout constraints, and a default image resource (`dice_1`).