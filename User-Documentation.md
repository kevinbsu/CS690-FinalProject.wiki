This document is to show how to run and use a running application.

### Run the application
* You can follow the steps in the [Deployment Document](https://github.com/kevinbsu/CS690-FinalProject/wiki/Deployment--Documentation) to run it in your local.

* The ConsoleUI will show the main menu for several selections:
  + First the application asks for username and display a welcome message
  + Then it displays the main operations for selections
  + You can use the following order of operations: Create Item, Attach Document, Display Item Details, Remove Item, and Exit Program!

<img width="366" alt="Welcome" src="https://github.com/user-attachments/assets/402d169c-9dcf-4797-8798-33ea48a6cada" />

* The application will display what option you selected
  + For Create Item, it will asks for user item, store, category, price, and purchase date details.
  + Then it displays a successfully message
  + Return back to the main menu until user ends the program

<img width="374" alt="Add" src="https://github.com/user-attachments/assets/e04b2197-c8a1-410a-a9ae-1b66121c979c" />

  + Check for duplicated item name and prompt for user actions to continue to add or drop action.
  + When user enter "y": 

<img width="594" alt="Add_Duplicated" src="https://github.com/user-attachments/assets/9965cae0-648d-4586-b3e0-5ef67ac3dccc" />

  + When user enter "n":

<img width="860" alt="DuplicatedNotAdded" src="https://github.com/user-attachments/assets/6ab1e18a-4638-436d-88c7-8efa8638a5b7" />

  + For AttachDocument operation, it asks for user first to enter the document details (note: please enter the item name you've created previously to match the item to document), category, description, and expire date
  + Then it displays the successfully message

<img width="393" alt="AttachDoc" src="https://github.com/user-attachments/assets/52921537-393f-452c-a3db-1c00a9c01147" />

  + For Display Item Details, it asks user for item name, and display two tables for item details and document details if any item matches

<img width="526" alt="Display" src="https://github.com/user-attachments/assets/cd82fd2e-9b71-4175-8b26-6332b05a6a5e" />

+ For Remove Item, it will displays what you've selected and ask for name of the item
  + Then if items match the user inputs, it will display the item successfully removed message
  + When you re-enter the same item name, it will show item not available for the operation

<img width="308" alt="Remove" src="https://github.com/user-attachments/assets/960df13d-cc20-4882-b237-3e27a1711934" />

  + To Exit the program, you either Ctrl+C or select option 5
  + It displays program ended!

<img width="231" alt="Exit" src="https://github.com/user-attachments/assets/f1719276-4ea3-4146-a908-a776b8cea9d5" />


There are total 3 files saved in the applications: item, document, and logs.
Items and Document db are kept separated and Logs are kept separated for all transactions.
When removed items, item details are removed, but policy and warranty still kept in Document files, and all operations are logged in files for identifying what happen to all the user's files.

### Test all the modules

<img width="1003" alt="TestPicture" src="https://github.com/user-attachments/assets/c35093e9-6239-4079-8650-8bf4a88b47fa" />

Note: Sometimes, one test case might randomly fail because the file is not fully deleted/clear out 18/20 times. This is a minor issue that won't affect the overall testing.
