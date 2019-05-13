## Advanced Click Actions

Advanced click option is used to be more precise about the correct option to
click. There are three kinds of options for selecting using the advance click
actions. They are **Resource Id**, **Text**, and **Xpath**. Below is an
illustration to use the Resource Id strategy.

![advance_action_resourceId](https://github.com/google/android-uiconductor/blob/master/images/advance_action_resourceId.gif)

The following examples are the syntax to click the date Resource Id, Text, and
Xpath.

**Resource ID Example**

In this example we use resource id to click the date. It is good practice to use
this, especially if there is no text visible for the source we want to click.
Uicd will automatically find the resource id on the screen and click it.

```
com.google.android.apps.nexuslauncher:id/clock
```

![date_click_example](https://github.com/google/android-uiconductor/blob/master/images/date_click_example.png)

**Text Example**

In this example we use text to click on Gmail. This is one of the multiple ways
to use a click text action.

```
Gmail
```

![gmail_text_example](https://github.com/google/android-uiconductor/blob/master/images/gmail_text_example.png)

**XML Examples**

In this example we want to click the second photo under "Thu, May 17, 2018". It
is impossible just using text or the resource id. In this case XML will be very
useful. Using XML is more dynamic compared to using resource id or text.

```xml
 //*[@resource-id='com.google.android.apps.photos:id/photos_photogrid_date_scrubber_view']//*[@class='android.view.ViewGroup' and @index='12']
```

```xml
 //*[@resource-id='com.google.android.apps.photos:id/photos_photogrid_date_scrubber_view']//androidviewViewGroup[@index='12']
```

![xml_click_example](https://github.com/google/android-uiconductor/blob/master/images/xml_click_example.png)

## Global Variable Validation Action

Global variable validation action is used with common java methods. In this
example we have set **$uicd_var = "Friday"**. Then we use the global variable
validation action to see if **$uicd_var contains "Friday"**.

![global_variable_validation_example.png](https://github.com/google/android-uiconductor/blob/master/images/global_variable_validation_example.png)

