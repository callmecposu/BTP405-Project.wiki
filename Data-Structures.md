### User
* username: String (required=True, unique=True)
* password: Binary (required=True)
* first_name: String (default='New User')
* last_name: String (default=''

### SpendingRecord
* userId: ObjectId (required=True)
* source: String (required=True)
* amount: Float (required=True)
* date: DateTime (required=True)
* category: String (required=True)
* tags: List (String(), default=[])
* note: String (required=False)