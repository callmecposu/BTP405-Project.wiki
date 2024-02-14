## User Routes

### GET /
* Description: Retrieve all users.
* Response: JSON object containing a list of users.
* Headers:
  * Content-Type: application/json
### GET /user/<id>
* Description: Retrieve a user by ID.
* Parameters:
  * id: User ID
* Response: JSON object containing user information.
* Headers:
  * Content-Type: application/json
### POST /user
* Description: Create a new user.
* Request Body: JSON object with username and password fields.
* Response: JSON object containing the newly created user.
* Headers:
  * Content-Type: application/json
  * Token (if authentication successful)
### POST /login
* Description: Log in a user.
* Request Body: JSON object with username and password fields.
* Response: JSON object indicating login success or failure.
* Headers:
  * Content-Type: application/json
  * Token (if authentication successful)
## SpendingRecord Routes

### POST /spendingRecord
* Description: Create a new spending record.
* Request Body: JSON object with spending record details.
* Response: JSON object containing the newly created spending record.
* Headers:
  * Content-Type: application/json
### PUT /spendingRecord/<id>
* Description: Edit an existing spending record.
* Parameters:
  * id: Spending record ID
* Request Body: JSON object with updated spending record details.
* Response: JSON object containing the edited spending record.
* Headers:
  * Content-Type: application/json
### GET /spendingRecord
* Description: Search for spending records.
* Query Parameters:
  * query (if none, set empty): Keyword to search for in records.
  * dateFrom (if none, set -1): Start date for date range filter.
  * dateTo (if none, set -1): End date for date range filter.
  * amountFrom (if none, set -1): Minimum amount for amount range filter.
  * amountTo (if none, set -1): Maximum amount for amount range filter.
  * category (if none, set empty): Category to filter records by.
  * sorting (if none, set date_desc): Field to sort records by.
* Response: JSON object containing the matching spending records.
* Headers:
  * Content-Type: application/json