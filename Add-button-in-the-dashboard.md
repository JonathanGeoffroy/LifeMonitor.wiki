# Activity
To add a button, you need in a first time to create the activity that you want to call with it. (for example : AddTreatmentActivity.java)

# Pictures
In order to create a new button, you need to add 3 pictures in the res/drawable-hdpi folder.
Each picture need to be approximately 90x120 pixels.
The first is the default picture, when nothing happens. (for example : addtreatment_default.png)
The second is the pressed picture, when the button is pressed (for example : addtreatment_pressed.png)
The third is the selected picture, when the button is selected (for example : addtreatment_selected.png)

# Drawable
To be displayed, the button need a drawable. So add a new xml in the res/drawable folder (for example : btn_addtreatment.xml) and add this code :

    <selector xmlns:android="http://schemas.android.com/apk/res/android">
        <item android:drawable="@drawable/addtreatment_pressed"
            android:state_focused="true"
            android:state_pressed="true" />
        <item android:drawable="@drawable/addtreatment_pressed"
            android:state_focused="false"
            android:state_pressed="true" />
        <item android:drawable="@drawable/addtreatment_selected" android:state_focused="true" />
        <item android:drawable="@drawable/addtreatment_default"
            android:state_focused="false"
            android:state_pressed="false" />
    </selector>

The code to change is all the "@drawable" elements, the names need to be the same as the pictures.

# Button
Now, you need to add the button in the layout. So, add in the res/layout/fragment_layout.xml the button code :

    <!--  Show configuration Button -->
        <Button
            android:id="@+id/btn_addtreatment"
            style="@style/DashboardButton"
            android:drawableTop="@drawable/btn_addtreatment"
            android:text="Show config" />

The code to change is the id used to identify the button ("@+id/btn_addtreatment") and the name of drawable ("@drawable/btn_addtreatment"). To minimize the error, I suggest to keep the same name.

# Action
Now, you need to add the action at the new button. To do this, go in the java/lifemonitor.application/model/MyActivity. Add the new button in the "Creating all buttons instances" section, for example : 

    // Dashboard Add treatment button
            Button btn_addtreatment = (Button) findViewById(R.id.btn_addtreatment);

And in the "Handling all button click events" section, call the Activity with this code :
 
    // Listening show configuration button click
    btn_addtreatment.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View view) {
            // Launching News Feed Screen
            Intent i = new Intent(getApplicationContext(), AddTreatmentActivity.class);
            startActivity(i);
        }
    });