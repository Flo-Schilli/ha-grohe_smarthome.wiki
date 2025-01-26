Notifications are shown in a todo list created for each device.

[[images/todo.png|ToDo List]]

### Interaction
Marking a todo list item as completed sets the notification as **read** in the Grohe API & App

#### Error Handling
* If an unknown combination gets returned from the API, it will be displayed as `Unknown: Category %d, Type %d`
* Consider creating an issue on GitHub if you see such a notification with the following information:
  * Notification Category
  * Notification Subcategory
  * Information on the meaning/context of the notification

* All of the above information can be found by viewing the corresponding notification in the Grohe App

#### Hint
At the moment, a refresh is needed for HA to recognize the notification as completed and display it as such.