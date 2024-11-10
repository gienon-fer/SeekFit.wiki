# Use case specifications

Shortcuts to use case specifications:

- [UC - IM1 - Add Item](#uc-im1---add-item)
- [UC - IM2 - Edit Item](#uc-im2---edit-item)
- [UC - IM3 - Remove Item](#uc-im3---remove-item)
- [UC - IM4 - Edit Tags](#uc-im4---edit-tags)
- [UC - IM5 - Create New Tag](#uc-im5---create-new-tag)
- [UC - IM6 - Delete User Tag](#uc-im6---delete-user-tag)
- [UC - IM7 - Edit Text Description](#uc-im7---edit-text-description)
- [UC - IM8 - Edit Photo](#uc-im8---edit-photo)
---

### UC-IM1 - Add Item

| **Element**             | **Description**                                                                                                                                                                                                                   |
|-------------------------|----------------------------------------|
| **ID**                  | UC-IM1                                |
| **Name**                | Add Item                              |
| **Functional Requirement**   | FR-3, FR-4                     |
| **Description**         | This use case allows users to add a new item, which could be a clothing piece or a complete outfit, to the system. |
| **Primary Actors**      | User                                  |
| **Pre-Conditions**      | The user is at the Wardrobe tab.   |
| **Trigger**      | The user click the add item button.   |
| **Main Flow**           | 1. System prompts the user to provide necessary details for the item (e.g., tags, descriptions, photos). <br> 2. User submits the details, and the system stores the item. <br> 3. The system stores the item. |
| **Acceptance Criteria** | The item is successfully added to the user’s collection and is visible in the gallery view. |
| **Tech Design**         | Database updates to include the new item. |
| **UI/UX Designs**       | Add item screen with fields for tags, descriptions, and photo upload option. |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               

---

### UC-IM2 - Edit Item

| **Element**             | **Description**                                                                                                                                                                                                                   |
|-------------------------|----------------------------------------|
| **ID**                  | UC-IM2                                |
| **Name**                | Edit Item                             |
| **Functional Requirement**   | FR-7, FR-8                      |
| **Description**         | This use case allows users to edit details of an existing item, including tags, descriptions, and photos. |
| **Primary Actors**      | User                                  |
| **Pre-Conditions**      | The item exists in the user’s collection. The user is at the Wardrobe gallery tab and clicks at the photo of the item they want to edit.   |
| **Trigger**             | 
| **Main Flow**           | 1. System displays current item details. <br> 2. User modifies the desired fields (tags, description, photo). <br> 3. User clicks the button to save changes. <br> 4. System saves changes. |
| **Acceptance Criteria** | The system reflects the updated information in the user’s gallery view after. |
| **Tech Design**         | Update existing database entries for the item. |
| **UI/UX Designs**       | Edit item screen same as to add item, with current item data pre-filled. |
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              
---

### UC-IM3 - Remove Item

| **Element**             | **Description**                                                                                                                                                                                                                   |
|-------------------------|----------------------------------------|
| **ID**                  | UC-IM3                                |
| **Name**                | Remove Item                           |
| **Functional Requirement**   | FR-38, FR-39                   |
| **Description**         | This use case allows users to delete an existing item from the system. |
| **Primary Actors**      | User                                  |
| **Pre-Conditions**      | The item exists in the user’s collection. The user views information about the item.|
| **Trigger**             | The user clicks delete button. |
| **Main Flow**           | 1. System prompst the user to confirm the deletion action. <br> 2. Upon confirmation, the system removes the item. |
| **Acceptance Criteria** | The item no longer appears in the user’s collection. |
| **Tech Design**         | Delete the item entry from the database, along with associated media files. |
| **UI/UX Designs**       | Confirm deletion pop-up with cancel/confirm options. |
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            

---

### UC-IM4 - Edit Tags
| **Element**             | **Description**                                                                                                                                                                                                                   |
|-------------------------|----------------------------------------|
| **ID**                  | UC-IM4                                |
| **Name**                | Edit Tags                             |
| **Functional Requirement**   | FR-9, FR-10                    |
| **Description**         | This use case allows users to add, edit, or remove tags for an item to help with organization and searching. |
| **Primary Actors**      | User                                  |
| **Pre-Conditions**      | The item exists in the user’s collection.  The user views information about the item.|
| **Trigger**             ||
| **Main Flow**           | 1. System shows existing tags. <br> 2. User inputs tag name in search box. Tag list is filtered based on user input. <br> 3. User either selects one from the list or jumps to creating new tag. <br> 4. System saves changes. |
| **Acceptance Criteria** | The tags appear updated when viewing the item details. |
| **Tech Design**         | Update tag entries associated with the item in the database. |
| **UI/UX Designs**       | Edit tags screen with options to add, remove, or change tags. |

---

### UC-IM5 - Create New Tag
| **Element**             | **Description**                                                                                                                                                                                                                   |
|-------------------------|----------------------------------------|
| **ID**                  | UC-IM5                                |
| **Name**                | Create New Tag                        |
| **Functional Requirement**   | FR-9.3                         |
| **Description**         | This use case allows users to create new tags that they can then assign to items. |
| **Primary Actors**      | User                                  |
| **Pre-Conditions**      | At least one item exists in the user's collection. The user views information about an item.                    |
| **Trigger**             | The user instead of adding tags from already defined ones click on the option to define a new tag of the viewed tag category. |
| **Main Flow**           | 1. System prompts the user to enter the tag name. <br> 2. User saves the new tag, which becomes available for item tagging. |
| **Acceptance Criteria** | The new tag appears as an option when editing or adding tags to an item. |
| **Tech Design**         | Add new tag entry to the database and make it available for tagging. |
| **UI/UX Designs**       | Edit tags secion in item view. |
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
---
### UC-IM6 - Delete User Tag 
| **Element**             | **Description**                                                                                                                                                                                                                   |
|-------------------------|----------------------------------------|
| **ID**                  | UC-IM6                                |
| **Name**                | Delete User Tag                       |
| **Functional Requirement**   |                        |
| **Description**         | This use case allows users to delete previously added tags. |
| **Primary Actors**      | User                                  |
| **Pre-Conditions**      | At least one item exists in the user's collection. The user views information about an item. At least one tag previously added by user exists.                    |
| **Trigger**             | The User holds the tag for 3 seconds to make a delete option apper and then proceeeds to click it.  |
| **Main Flow**           | 1. System prompst the user to confirm the deletion action. <br> 2. Upon confirmation, the system removes the tag. |
| **Acceptance Criteria** | The tag no longer appears as an option when editing or adding tags to an item. |
| **Tech Design**         | Delete the tag entry from the database. |
| **UI/UX Designs**       | Confirm deletion pop-up with cancel/confirm options. |

---

### UC-IM7 - Edit Text Description
| **Element**             | **Description**                                                                                                                                                                                                                   |
|-------------------------|----------------------------------------|
| **ID**                  | UC-IM6                                |
| **Name**                | Edit Text Description                 |
| **Functional Requirement**   | FR-7, FR-8                      |
| **Description**         | This use case allows users to add or edit a textual description for an item. |
| **Primary Actors**      | User                                  |
| **Pre-Conditions**      | The item exists in the user’s collection. User is viewing the information about an item. |
| **Trigger**             | User clicks the button to edit items description.|
| **Main Flow**           | 1. System displays the current description. <br> 2. User modifies or enters a new description. <br> 3. User clicks the button to save the edited description. <br> 4. System saves changes. |
| **Acceptance Criteria** | The updated description is visible when viewing item details. |
| **Tech Design**         | Update description field in the item’s database entry. |
| **UI/UX Designs**       | Edit description screen with text box for entry. |
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            

---

### UC-IM8 - Edit Photo
| **Element**             | **Description**                                                                                                                                                                                                                   |
|-------------------------|----------------------------------------|
| **ID**                  | UC-IM7                                |
| **Name**                | Edit Photo                            |
| **Functional Requirement**   | FR-1, FR-2                     |
| **Description**         | This use case allows users to update the photo associated with an item, either by uploading from the gallery or taking a new photo. |
| **Primary Actors**      | User, Local File System, Camera      |
| **Pre-Conditions**      | The item exists in the user’s collection. |
| **Trigger**             |User is viewing the information about an item. The user clicks on the edit photo button.|
| **Main Flow**           | 1. System provides options to upload a photo from the gallery or take a new photo. <br> 2. User selects the preferred option and provides the photo. <br> 3. System saves the new photo. |
| **Acceptance Criteria** | The updated photo is displayed with the item in the gallery view. |
| **Tech Design**         | Update photo entry and save new media file, replacing any existing one. |
| **UI/UX Designs**       | Edit photo screen with gallery and camera options. |
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        

---
