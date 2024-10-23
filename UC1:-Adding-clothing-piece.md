| **Element** | **Description** |
|--------------------|----------------------------------------------------------|
| **ID** | UC1 |
| **Name**     | Adding clothing piece           | 
| **Purpose**     | Adding a new clothing piece to user's wardrobe. | 
| **Primary actors**  | User |
| **Pre-conditions**  | User is on the wardrobe tab (clothing subtab) |
| **Trigger** | User clicks "Add clothes" button. |
| **Main flow**       | 1. User is on the Wardrobe tab (Clothing subtab).<br>2. User clicks on the icon to add a new garment.<br>3. The app navigates to the device’s gallery view, which also allows taking a photo.<br>4. User picks a photo from the gallery or takes a new one.<br>5. The app navigates to the added item template.<br>6. User enters information such as tags and description.<br>7. User clicks OK to confirm.<br>8. The app returns to the Wardrobe gallery view, showing the newly added garment. |
| **Post-conditions** | The new clothing piece is added and displayed in the Wardrobe gallery view. |
| **Alternative flow**| **AF1: User cancels after selecting photo** <br> 1. After selecting or taking a photo, user clicks Cancel.<br>2. The app navigates back to the Wardrobe gallery view without saving the garment.<br><br>**AF 2: User exits during gallery/camera view**<br> 1. User cancels the action before selecting or taking a photo.<br>2. The app returns to the Wardrobe gallery view.<br><br>**AF 3: User exits during entering tags**<br>1. App displays a message prompting the user to confirm cancelation.<br>2. The user either confirms cancelation and goes back to the Wardrobe gallery or declines cancelation and goes back to adding tags.<br><br>**AF 4: App fails to save due to connectivity or error**<br> 1. App displays an error message after trying to save.<br>2. User retries or cancels and returns to the Wardrobe gallery.<br><br>**AF 5: Unsupported photo format**<br> 1. User selects an unsupported image format.<br>2. App displays an error message.<br>3. User selects a different photo or cancels. |
