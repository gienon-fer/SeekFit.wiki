| **Element** | **Description** |
|--------------------|----------------------------------------------------------|
| **ID** | UC5 |
| **Name** | Creating Group Chat | 
| **Purpose** | Allows a user to create a new group chat. | 
|**Description**| This use case outlines the steps a user takes to create a new group within the chat application. It details the interactions between the user and the system, including inputting the group name, adding members, and confirming the creation of the group. |
| **Primary actors** | User (Group owner) |
| **Preconditions** | The user must be logged in.<br> The user must be on the "Groups" subtab of social features tab. |
| **Trigger** | The user clicks "Create New Group" button. |
| **Main flow** |1. The system prompts the user to enter a group name. <br>2. The user enters the desired group name.<br>3. The system prompts the user to add members of the user's friend list to the group.<br>4. The user selects members from their friend list.<br>5. The user confirms the creation of the group.<br>6. The system creates the group with the specified name and members.|
| **Post-conditions** | A new group chat is created with the given name and members.<br>The user is added as the owner of the group. |
| **Alternative flow**| **AF1: User Cancels Group Creation**<br>**1.** At any point before confirming the creation of the group, the user chooses to cancel the operation.<br>**2.** The system discards all entered information, and no group is created.<br><br>**AF2: User Attempts to Create Group without Members**<br>**1.** After entering a group name, the user proceeds without selecting any members.<br>**2.** The system displays a prompt reminding the user that adding members is required.<br>**3.** The user is prompted to select members or cancel.