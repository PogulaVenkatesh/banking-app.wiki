**#  Welcome to Venkatesh banking-app wiki || Description# !**


### Here's a detailed description of each REST controller in banking-app project, along with potential uses for the project.

# 1. POST Mapping: Create Account
Description:
This REST endpoint allows clients to create a new bank account.
The client sends a request with the necessary account details (such as id, accountHolderName, and balance), and the server will create a new account entry in the system.

# 2. GET Mapping: Get Account By ID
Description:
This REST endpoint retrieves the details of an existing bank account based on the account ID.
The client sends a request with the account ID, and the server returns the account information (such as id, accountHolderName, and balance).

# 3. PUT Mapping: Deposit Money
Description:
This endpoint allows the client to deposit money into an existing account.
The client sends a request with the account ID and the deposit amount. The balance of the specified account is updated accordingly.

# 4. PUT Mapping: Withdraw Money
Description:
This endpoint allows the client to withdraw money from an existing account.
The client provides the account ID and withdrawal amount, and the system updates the account balance after validating sufficient funds.

# 5. GET Mapping: Get All Accounts
Description:
This endpoint retrieves a list of all bank accounts in the database.
The client receives a collection of all existing accounts, including account ID, holder name, and balance.

# 6. DELETE Mapping: Delete Account  By ID
Description:
This REST endpoint allows the client to delete a bank account.
The client provides the account ID, and the account is removed from the database.
