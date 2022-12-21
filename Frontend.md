## Developing in frontend
This section covers how to install and configure android studio to begin
development in the frontend of the application.

### Installation
Windows
1. Begin by downloading the latest version of android studio from
   https://developer.android.com/studio
2. Launch the .exe file and follow the installation wizard

Mac
1. Begin by downloading the latest version of android studio from
   https://developer.android.com/studio
2. Launch the android studio DMG file
3. Drag and drop android studio into applications folder, launch it and follow the installation wizard

Linux
1. Unpack the .zip file to appropriate location such as /usr/local/
2. Open terminal, navigate to android-studio/bin/ and execute studio.sh
3. Follow the setup wizard

### Starting development
1. Launch Android Studio
2. Make sure you have cloned the "Namaste" github repo
3. In Android Studio click File -> Open... and navigate to the github repo
3. Choose the "frontend" directory and open it
4. In the device manager tab create a new device, we recommend creating a Pixel 3a API33
   note: this is the emulator required for Android Studio it might take a couple GBs of space
5. Select the newly created device in the upper right bar that displays available devices
6. Click edit configurations next to the previous bar and choose "app"
7. You may now use "run app"/ "play" button to start emulation and development



## Classes and their functionalities
This section covers all the frontend classes that the application contains and how
they are used.

### LoginActivity
```
  This is the first activity that the app starts on. User has two buttons; "Login" creates a 
  post request to the backend /api/users/login with the login details with the
  inputted username and password. If the response code is equal to 200 the current activity
  changes to MainActivity. The response contains the sessionId that is later used for GET
  and POST request that require it.
  If the code isn't 200 it stays on the current activity and shows the user an error msg.
  "Register" button changes the current activity to RegisterActivity.
```

### RegisterActivity
```
  "Register" button sends a post request to the backend /api/users/register/ if it returns code
  200 it means that the post request was successful and the activity changes back to LoginActivity
  else it shows the user an error msg.
  "Cancel" button simply changes the activity back to LoginActivity.

```

### MainActivity
```
  Gets the sessionId from the headers that LoginActivity sends via the POST request and sends
  a GET request to /api/restaurants/all/ .
  The GET request returns restaurant names, -descriptions and -items. These
  are then used to create corresponding restaurant buttons.

  Clicking on one of the buttons sends the corresponding restaurants item informations and
  changes the current activity to RestaurantActivity.
  
  Sidepanel has options "Order", "About", "LogOut", "Dark mode", "Account", each of which
  will change the current activity to the corresponding <name>Activity.

```

### RestaurantActivity
```
  Gets the restaurant items information from MainActivity and uses these to create buttons
  for each item that the restaurant has.

  Clicking on one of the buttons sends a POST request to /api/restaurants/orders in addition to this
  the user's session ID is saved to external memory on the device and can be changed from there to
  search for orders from other users or use the admin id to find all orders.
  
  The post request contains a JSON in format:
  {
    "rest_id": <restaurant_id>,
    "item_id": <item_id> (currently always 1 because there is only 1 item per restaurant),
    "amount": <amount> (currently 1 because you can only send one order at a time),
    "description": "Oulu"
  }
```

### OrderActivity
```
   Uses the sessionID provided in the external memory that was saved in the previous activity.
   Posts this into /api/restaurant/order/history to get order informations and credit card
   details from all the orders that the said sessionID has made.
```

### OkHttpPostRequest
```
  Sends the POST requests depending on which activity calls it.
  In case the activity that calls it is LoginActivity it sends a
  JSON in format.
  {
    "username": <user_input>,
    "password: <user_input>
  }
  If it is MainActivity it is instead:
  {
    "rest_id": <restaurant_id>,
    "item_id": <item_id>,
    "amount": <amount>,
    "description": <location>
  }
  In addition to these it will also send a sessionId.
```

### OkHttpGetRequest
```
  Currently only used for getting restaurant information from the backend. Requires
  the current sessionId that is provided with successful Login.

  The response contains:
    -Restaurant names
    -Restaurant descriptions
    -Restaurant products
  Sends a JSON to backend in format
  {
    "username": <user_input>,
    "password: <user_input>
  }
```

### EmulatorDetection
```
   Checks whether the device using the application is a generic emulator or not.
```

### AdminActivity
```
   This is a hidden activity that the user can only access if he has admin rights.
   In addition to this he also needs to know a hidden password that can be found
   from the source code. This tab shows all the registered usernames, 
   their passwords and their admin statuses. The users' admin status can also
   be elevated or de-elevated from this panel.
```

### AccountActivity

```
   Currently just a placeholder activity that contains the username of the current user.
```


