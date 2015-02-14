Welcome to the ConsumablePriceIndex wiki!

# Property File
the system looks for the property file in ~/.cpi/config. the properties in the file are as files:
* **InstanceId** : this is primarily used to lookup the PropertyEncryptionKey if using encrypted properties. this is the lookup key for the table
* **AwsAccessKeyId** - this is the access key for amazon aws for the product api
* **AwsSecretKey** - this is the secret key for amazon aws for the product api
* **AwsRegion** - this is the amazon aws region for the api
* **AssociateTag** - this is the associate tag for the amazon api
* **WalmartApiKey** - this is the walmart api key
* **PropsToEncrypt** - if you want any of the keys encrypted with the EncryptProperties util, then put those properties here separated by commas

# Encrypted Properties
the encryption key for the properties in this file will be pulled from one of two places:
* it first looks for a DynamoDB table called InstanceConfig and tries to get the PropertyEncryptionKey by looking up the Id key (from the InstanceId of the property file). to use this mechanism, you should have the DynamoDB access use the IAM control mechanism defined here: http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/UsingIAMWithDDB.html
* if the system cannot get an encryption key from above, it will pull the value from the environment variable called CPI_ENC_KEY

# Utilities
there are three utilities:

## EncryptProperties
this tool can be used to encrypt and decrypt the encrypted properties of a property file. the properties that will be encrypted or decrypted are found in the PropsToEncrypt property

## SetupNewProduct
this is a tool used to help setting up a new product in the databases

## OfferServer
this is the main daemon that will grab the data as setup in the db