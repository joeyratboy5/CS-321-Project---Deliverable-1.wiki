Use Case 1: Create Account

Actors: User, System

Description: User enters their name, ID, and email on the IntroScreen. The system creates a new User instance and sets it as the active user.


Use Case 2: View Account Details

Actors: ActiveUser, AccountScreen

Description: Displays the active user’s name, ID, and balance on the AccountScreen.


Use Case 3: Initiate Transfer

Actors: ActiveUser, TransferScreen

Description: User opens the TransferScreen, enters a destination ID and amount, and submits the transfer request.


Use Case 4: Validate and Confirm Transfer

Actors: ActiveUser, PromptScreen 

Description: System validates the destination ID and amount, then shows a confirmation or error on the PromptScreen.


Use Case 5: Complete Transfer and Notify

Actors: ActiveUser, DestinationUser, NotificationService

Description: Funds are transferred between users, and both are notified of the transaction result.

Class Diagram: 

User --> [Create Account]

 │             │

 │         [View Account]

 │             │

 ------> [Transfer Money] --> [PromptScreen] --> [NotificationService]