Locksmith is a data service provided by Unlock, while it currently serves a number of use cases, one its main use cases is the ability to store data associated with Locks (and Keys) off chain. 

Generally, lock owners have the ability to provide/update their information by providing an appropriate signature with their request.

The information being provided and the associated signature are expected to be [EIP 712 compliant](https://eips.ethereum.org/EIPS/eip-712)

The signature of the body should be provided as the `Authorization` header of the request in the following format:  
 `Bearer <Base64 encode (signature)>`