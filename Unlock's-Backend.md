First, an important note: the backend server is a convenience layer. This means that the whole Unlock application should NOT require it to actually perform its "fully decentralized service".

The fully decentralized service covers the following uses cases:
* A creator deploys a lock using their own crypto wallet (Metamask... etc),
* A creator checks whether a given visitor has a valid key,
* A consumer purchases a key from their own crypto wallet on a site which has a lock.

The backend service will provide a set of services on top of the fully decentralized service.
The first and most obvious service will be user accounts. This will enable more features, such as keeping track of previously deployed locks, or checking out with credit card.
Another important backend service is the ability to use an OAuth-like dance to verify ownership of a key.