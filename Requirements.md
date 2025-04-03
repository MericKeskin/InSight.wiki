## Glossary
   * **RS**: Reliability Score
   * **PS**: Participation Score
   * **API**: Application Programming Interface
   * **GDPR**: General Data Protection Regulation
   * **KVKK**: Turkish Personal Data Protection Law (Kişisel Verileri Koruma Kanunu)
   * **W3C**: World Wide Web Consortium

### User Types
   * **User**: Refer to any account using the app.
   * **Anon**: Users without a verified account.
   * **Regi**: Users with verified accounts.
   * **Admin**: Site administrative users. 

### Content Types
   * **Content**: Refer to any User-created content inside the app.
   * **Map Log**: Any Content with location information supplied.
   * **Alert**: Recent updates. Volatile. Image is optional. Location is optional.
   * **Report**: Updates to document. Date is mandatory. Image is optional. Location is optional.
   * **Boycott**: Brand or business to boycott. Brand or business name is mandatory. Boycott reason is mandatory. Location is optional.
   * **Support**: Brand or business to support. Brand or business name is mandatory. Support reason is mandatory. Location is optional.
   * **Notice**: Negative feedback over any Content. Notice reason is mandatory.

### Regi Scores
   * **Reliability Score**: Calculated from other Regi's content approvals and disapprovals.
   * **Participation Score**: Calculated from the Regi's content participation.

### Scenes
   * **Map**: A regional map showing the locations of the Contents.
   * **Feed**: A listed view of Contents.

<details open>
<summary><h1>1. Functional Requirements</h1></summary>

   <details open>
   <summary><h2>1.1 User Requirements</h2></summary>

   * <h3>1.1.1 Registration and Login</h3>

      * 1.1.1.1 Anons shall: 
         * 1.1.1.1.1 Be able to register by giving the following information; email address, password, username.
         * 1.1.1.1.2 Be able to verify their accounts via email address.
      * 1.1.1.2 Regis shall:
         * 1.1.1.2.1 Be able to log in by giving the following information: email address and password.
         * 1.1.1.2.2 Be able to log out.
         * 1.1.1.2.3 Be able to reset their passwords using the 'Forgot Password?' option.
      * 1.1.1.3 Admins shall:
         * 1.1.1.3.1 Be able to log in by giving the following information: email address and password.

   * <h3>1.1.2 Account Configuration</h3>

      * 1.1.2.1 Anons shall:
         * 1.1.2.1.1 Verify their account via email address before they can be considered Regis.
         * 1.1.2.1.2 Not be able to perform any account configurations.
      * 1.1.2.2 Regis and Admins shall:
         * 1.1.2.2.1 Be able to delete their accounts.
         * 1.1.2.2.2 Be able to change password.
         * 1.1.2.2.3 Not be able to change their username and email address.

   * <h3>1.1.3 App Configuration</h3>

      * <h4>1.1.3.1 Notifications</h4>

         * 1.1.3.1.1 Users shall:
            * 1.1.3.1.1.1 Be able to enable or disable the setting for getting any notifications.
         * 1.1.3.1.2 Anons shall:
            * 1.1.3.1.2.1 Not be able to view the setting for getting notifications for any recent content. (Enabled by default.)
            * 1.1.3.1.2.2 Not be able to view the setting for getting notifications from followed accounts.
            * 1.1.3.1.2.3 Not be able to view the setting for getting notifications for any Notice.
         * 1.1.3.1.3 Regis shall:
            * 1.1.3.1.3.1 Be able to enable or disable the setting for getting notifications for any recent content.
            * 1.1.3.1.3.2 Be able to enable or disable the setting for getting notifications from followed accounts.
            * 1.1.3.1.3.3 Not be able to view the setting for getting notifications for any Notice.
         * 1.1.3.1.4 Anons shall:
            * 1.1.3.1.4.1 Be able to enable or disable the setting for getting notifications for any recent content.
            * 1.1.3.1.4.2 Be able to enable or disable the setting for getting notifications from followed accounts.
            * 1.1.3.1.4.3 Be able to enable or disable the setting for getting notifications for any Notice.

      * <h4>1.1.3.2 Theme</h4>

         * 1.1.3.2.1 Users shall:
            * 1.1.3.2.1.1 Be able to select any theme.
    
   * <h3>1.1.4 User-to-User Interactions</h3>

      * 1.1.4.1 Users shall:
         * 1.1.4.1.1 Be able to view any Regi's RS.
         * 1.1.4.1.2 Be able to view any Regi's CS.
      * 1.1.4.2 Anons shall:
         * 1.1.4.2.1 Not be able to view any User's username. All usernames shall be seen as "Anonymous"
         * 1.1.4.2.2 Not be able to follow any User.
      * 1.1.4.3 Regis shall:
         * 1.1.4.3.1 Be able to view any Regi's username.
         * 1.1.4.3.2 Not be able to view any Admin's username. Admin usernames shall be seen as "Admin"
         * 1.1.4.3.3 Be able to follow any Regi's.
      * 1.1.4.4 Admins shall:
         * 1.1.4.4.1 Be able to view any Regi's and Admin's username.
         * 1.1.4.4.2 Be able to follow any User.
         * 1.1.4.4.3 Be able to ban any Regi's regarding Notices.

   * <h3>1.1.5 User-to-Platform Interactions</h3>

      * <h4>1.1.5.1 User-to-Content</h4>

         * 1.1.5.1.1 Users shall:
            * 1.1.5.1.1.1 Be able to view any Content excluding Notices.
         * 1.1.5.1.2 Anons shall:
            * 1.1.5.1.2.1 Not be able to view Notices.
            * 1.1.5.1.2.2 Be able to create Alerts.
            * 1.1.5.1.2.3 Not be able to create any other Content.
            * 1.1.5.1.2.4 Not be able to approve or disapprove any Content.
            * 1.1.5.1.2.5 Not be able to notice any Content.
            * 1.1.5.1.2.6 Not be able to delete any Content. To delete their own, they shall register.
         * 1.1.5.1.3 Regis shall:
            * 1.1.5.1.3.1 Not be able to view Notices.
            * 1.1.5.1.3.2 Be able to create any Content.
            * 1.1.5.1.3.3 Be able to approve or disapprove any Content.
            * 1.1.5.1.3.4 Be able to notice any Content.
            * 1.1.5.1.3.5 Be able to delete their Content.
            * 1.1.5.1.3.6 Not be able to delete other's Content.
         * 1.1.5.1.4 Admins shall:
            * 1.1.5.1.4.1 Be able to view Notices.
            * 1.1.5.1.4.2 Be able to resolve or dismiss Notices.
            * 1.1.5.1.4.3 Not be able to create any Content.
            * 1.1.5.1.4.4 Not be able to approve or disapprove any Content.
            * 1.1.5.1.4.5 Not be able to notice any Content.
            * 1.1.5.1.4.6 Be able to delete any Content.

      * <h4>1.1.5.2 User-to-Scene</h4>

         * 1.1.5.2.1 Users shall:
            * 1.1.5.2.1.1 Be able to switch between Map and Feed scenes.
         * 1.1.5.2.2 Anons shall:
            * 1.1.5.2.2.1 Not be able to use filter on Feed.
         * 1.1.5.2.3 Regis shall:
            * 1.1.5.2.3.1 Be able to filter Contents as "All" and "Follows" on Feed and Map.
         * 1.1.5.2.4 Admins shall:
            * 1.1.5.2.4.1 Be able to filter Contents as "All", "Follows", and "Notices" on Feed.
            * 1.1.5.2.4.2 Be able to filter Contents as "All" and "Follows" on Map.

   </details>

   <details open>
   <summary><h2>1.2 System Requirements</h2></summary>

   * <h3>1.2.1 Content</h3>

      * <h4>1.2.1.1 Map Log</h4>

         * 1.2.1.1.1 Shall have the title.
         * 1.2.1.1.2 May have an image/images.
         * 1.2.1.1.3 Shall have the location.
         * 1.2.1.1.4 Shall have the color.
         * 1.2.1.1.5 Shall have the approve and disapprove information.
         * 1.2.1.1.6 Shall have the author's username.
         * 1.2.1.1.7 Shall have the publish date.

      * <h4>1.2.1.2 Alert</h4>

         * 1.2.1.2.1 Shall be volatile; removed from the app after a while.
         * 1.2.1.3.2 Shall have the description.
         * 1.2.1.2.3 May have an image/images.
         * 1.2.1.2.4 May have the location.
         * 1.2.1.2.5 Shall have the approve and disapprove information.
         * 1.2.1.2.6 Shall have the approve and disapprove option.
         * 1.2.1.2.7 Shall have the author's username.
         * 1.2.1.2.8 Shall have the publish date.

      * <h4>1.2.1.3 Report</h4>

         * 1.2.1.3.1 Shall have the report date.
         * 1.2.1.3.2 Shall have the description.
         * 1.2.1.3.3 May have an image/images.
         * 1.2.1.3.4 May have the location.
         * 1.2.1.3.5 Shall have the approve and disapprove information.
         * 1.2.1.3.6 Shall have the approve and disapprove option.
         * 1.2.1.3.7 Shall have the author's username.
         * 1.2.1.3.8 Shall have the publish date.

      * <h4>1.2.1.4 Boycott</h4>

         * 1.2.1.4.1 Shall have the brand/business name.
         * 1.2.1.4.2 Shall have the boycott reason.
         * 1.2.1.4.3 May have an image/images.
         * 1.2.1.4.4 May have the location.
         * 1.2.1.4.5 Shall have the approve and disapprove information.
         * 1.2.1.4.6 Shall have the approve and disapprove option.
         * 1.2.1.4.7 Shall have the author's username.
         * 1.2.1.4.8 Shall have the publish date.

      * <h4>1.2.1.5 Support</h4>

         * 1.2.1.5.1 Shall have the brand/business name.
         * 1.2.1.5.2 Shall have the support reason.
         * 1.2.1.5.3 May have an image/images.
         * 1.2.1.5.4 May have the location.
         * 1.2.1.5.5 Shall have the approve and disapprove information.
         * 1.2.1.5.6 Shall have the approve and disapprove option.
         * 1.2.1.5.7 Shall have the author's username.
         * 1.2.1.6.8 Shall have the publish date.

      * <h4>1.2.1.6 Notice</h4>

         * 1.2.1.6.1 Shall have the Content to notice.
         * 1.2.1.6.2 Shall have the notice reason.
         * 1.2.1.6.3 Shall have the "Resolve" and "Dismiss" option.
         * 1.2.1.6.4 Shall have the author's username.
         * 1.2.1.6.5 Shall have the publish date.

   * <h3>1.2.2 Scene</h3>

      * <h4>1.2.2.1 Map</h4>

         * 1.2.2.1.1 Shall have the map.
         * 1.2.2.1.2 Shall have all Map Logs shown in their location inside the map.

      * <h4>1.2.2.2 Feed</h4>

         * 1.2.2.1.1 Shall be scrollable.
         * 1.2.2.1.2 Shall have a listed view to show Contents.
         * 1.2.2.1.3 Shall have filtering options as "All" and "Follows"

   * <h3>1.2.3 Account</h3>

      * 1.2.3.1 Shall have unique email address. The attempt to create a new account with an existing email address shall prompt a warning.
      * 1.2.3.2 When deleted, all information including the email address, password, and username shall be deleted from the database.
      * 1.2.3.3 When deleted, all Contents created by deleted account shall be deleted from the database.
      * 1.2.3.4 When deleted, all approvals and disapprovals shall be deleted from the database.

   </details>

</details>

<details open>
<summary><h1>2. Non-Functional Requirements</h1></summary>

   * <h3>2.1 Platforms</h3>

      * 2.1.1 The application shall be available for Web, Android, and iOS platforms.
      * 2.1.2 The web version of the application shall be compatible with commonly used web browsers, including Google Chrome, Mozilla Firefox, and Safari.
      * 2.1.3 The Android version of the application shall be compatible with Android 5.0 and higher.
      * 2.1.4 The iOS version of the application shall be compatible with iOS 15 and higher.

   * <h3>2.2 Security</h3>

      * 2.2.1 User authorization information shall be encrypted.
      * 2.2.2 The application shall implement strong password requirements and provide guidance to users on creating secure passwords.

   * <h3>2.3 Privacy and Ethical Considerations</h3>

      * 2.3.1 The platform shall protect personal information and contact information, adherence to copyrights, and licensing considerations; according to [GDPR](https://gdpr-info.eu/)/[KVKK](https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=6698&MevzuatTur=1&MevzuatTertip=5) rules.
      * 2.3.2 The application shall have a concrete "Community Guidelines" to bring Users on the same page in terms of appropriate content and behavior allowed on the platform.

   * <h3>2.4 Restricted Content</h3>

      * 2.4.1 The application shall not contain adult content.
      * 2.4.2 The application shall not contain criminal content and gore.

</details>