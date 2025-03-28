# Welcome to the CS690-FinalProject wiki!

### Business Requirement
* BR1: We create a software that helps users remember the details of their purchase details, warranties, policy, etc. and reduce the duplicated purchase items.
* BR2: We create headings for categories (date, status, type of items) to keep track of the details and allow users to search through items quickly. 
* BR3: We create the attachment for the documents, warranties, policies to track valuable items and insurance review in case of damage.
* BR4: We create push notifications on duplicated items, repurchase items, expiring documents (date, status) that come with the valuable items.
* BR5: We increase the security of the platform by integrating authentication for each user.
* Objective of BR is to create a system that help users retain important details about their valuable assets or purchased items. Generally, valuable assets have warranty to help 100% of the replacement cost and the functionality of this system allow users to attach a important documents. In addition, the system separates different category of items to reduce the number of duplicated purchases. Essentially, this functionality reduce the duplication purchase by 50% of similar types.

### Use Cases

* ID: UC1
* Actor: User
* Flow:
  1. User logins into the software
  2. User performs CRUD operations ( create, update, delete)
  3. User submits item names, descriptions, warranties, policies, and other necessary details
  4. User receives successful message (ie. "items created", "items removed etc.)
  * Frequency of use: everyday purchases or use (whenever the user needs)


* UC1: Manage and collect users purchase details

  * [FR1: Users shall be able to use CRUD operations](https://github.com/kevinbsu/CS690-FinalProject/issues/1)
  * [FR2: Users shall be able to login](https://github.com/kevinbsu/CS690-FinalProject/issues/2)
  * [FR3: Users shall be able to add input fields](https://github.com/kevinbsu/CS690-FinalProject/issues/3)
  * [FR4: Users shall receive an alert message upon completion](https://github.com/kevinbsu/CS690-FinalProject/issues/4)
  * [NFR1: UI is friendly and not distractive](https://github.com/kevinbsu/CS690-FinalProject/issues/14)

* ID: UC2
* Actor: User
* Flow:
  1. User logins into the software
  2. User can scroll, minimize and search the category headings for type of items
  3. User only sees the category items related to the search options (check boxes, radio button)
  4. User can expand the details of the items with the arrow down
  * Frequency of use: Regular (24/7) uses to check items

* UC2: Manage different views of the category (ie. easier to locate items)

  1. [FR1: Users shall see category headings](https://github.com/kevinbsu/CS690-FinalProject/issues/5)
  2. [FR2: Users shall be able to view more](https://github.com/kevinbsu/CS690-FinalProject/issues/6)
  3. [NFR1: Users shall be able to use search options ](https://github.com/kevinbsu/CS690-FinalProject/issues/7)
 
* ID: UC3
* Actor: User
* Flow:
  1. User logins into the software
  2. User can attach documents (ie. warranties, policies, store details)
  3. User receives an alert "success" message once completed
  4. User receives push notifications on some occasion of status (ie. expiring, repurchase items)
  5. User can view this documents under the product anytime
  * Frequency of use: Not regular uses (Once a month for reconcile)

* UC3: Manage documents for insurance, warranties, policies in case of damage

  1. [FR1: Users shall be able to attach documents](https://github.com/kevinbsu/CS690-FinalProject/issues/8)
  2. [FR2: Users shall see upload button and files format](https://github.com/kevinbsu/CS690-FinalProject/issues/15)
  3. [FR3: Users shall see the document section under each item](https://github.com/kevinbsu/CS690-FinalProject/issues/16)
  4. [NFR1: Users shall see push notification](https://github.com/kevinbsu/CS690-FinalProject/issues/9)
 
* ID: UC4 (Non-Functional Req.)
* Actor: System (Security/Authentication - ie. Confidentiality, Data-Integrity)
* Flow:
  1. System asks for user login and authentication
  2. System checks for user's persistence storage
  3. Systems throw error if not exist or not successful
  4. Systems show an alert message asking users to "create new account or re-enter the passwords".
  * Frequency of use: Regularly, every time the users login

* UC4: Manage security layers of login system (authentication layer)

  1. [NFR1: System Login ](https://github.com/kevinbsu/CS690-FinalProject/issues/10)

* ID: UC5 (Non-Functional Req.)
* Actor: System (Usability)
* Flow:
  1. Users login the software
  2. Systems show username and passwords input fields
  3. All the buttons on the logins, CRUD operations, and details of items, etc. are visible and accessible
  4. Users logout the software and show alert message successful
  * Frequency of use: Regularly, every time the users login and logout

* UC5: Usability of the applications 

  1. [NFR2: User interfaces of the application](https://github.com/kevinbsu/CS690-FinalProject/issues/11)

* ID: UC6 (Non-Functional Req.) *Optional*
* Actor: System (Accessible by disabilities)
* Flow:
  1. Users login the software
  2. Users can access to keyboard, see alt text for images
  3. Users see highlights elements for easy access
  4. Users see errors
  * Frequency of use: Regular uses

* UC6: WCAG for disabilities

  1. [NFR3: WCAG requirements](https://github.com/kevinbsu/CS690-FinalProject/issues/12)

* ID: UC7 (Non-Functional Req.)
* Actor: System (Performance)
* Flow:
  1. Users login the software
  2. Users see critical features within 3-5 seconds (tolerance before users exit the application)
  3. Users submits the input fields and see an alert messages (3-5 seconds within submission)
  4. Users see errors for incomplete input fields
  * Frequency of use: Regular uses

* UC7: System performance

  1. [NFR4: System Performance Requirement](https://github.com/kevinbsu/CS690-FinalProject/issues/13)
