The Unlock Protocol's Lock contracts are contracts that yield Non fungible tokens that comply with the [ERC 721 Standard](http://erc721.org/).

The standard allows for the tokens to have accompanying metadata associated.  Associated metadata can be used to support a number of downstream use case.

Locksmith, a web service handling data needs for Unlock, serves this metadata. 

## Retrieving Key Metadata
Send a GET request to: `<locksmith host>'/api/key/<lock address>/<token id>`

## Updating Key Metadata

The Lock owner, has the ability to update the token metadata as they see fit. 
We provide two layers or metadata: defaults for all keys associated with this lock and key specific metadata.

### Providing default metadata for all keys associated with a Lock.

Send a PUT request to: `<locksmith host>/api/key/<Lock Address>`

The request is expected to be singed in a fashion similar to the way other [request to Locksmith have been signed](https://github.com/unlock-protocol/unlock/wiki/Signing-Request-for-Locksmith).

Example body:
```javascript
    {
        types: {
          EIP712Domain: [
            { name: 'name', type: 'string' },
            { name: 'version', type: 'string' },
            { name: 'chainId', type: 'uint256' },
            { name: 'verifyingContract', type: 'address' },
            { name: 'salt', type: 'bytes32' },
          ],
          LockMetadata: [
            { name: 'address', type: 'address' },
            { name: 'name', type: 'string' },
            { name: 'description', type: 'string' },
            { name: 'image', type: 'string' },
          ],
        },
        domain: {
          name: 'Unlock',
          version: '1',
        },
        primaryType: 'LockMetadata',
        message: 
    {
            LockMetaData: {
              name: 'A Lock Name',
              description: 'Default Key Description',
              address: '0xLockAddress',
              owner: '0xLock Owner Address',
              image: 'http://image.location.url',
            },
          }
    ,
      }
    }
```

### Updating Key Specific Details
Request to update  Key Specific details are quite similar, expecting payloads of the following shape:

Example body:
```javascript
    {
        types: {
          EIP712Domain: [
            { name: 'name', type: 'string' },
            { name: 'version', type: 'string' },
            { name: 'chainId', type: 'uint256' },
            { name: 'verifyingContract', type: 'address' },
            { name: 'salt', type: 'bytes32' },
          ],
          KeyMetadata: [],
        },
        domain: {
          name: 'Unlock',
          version: '1',
        },
        primaryType: 'KeyMetadata',
        message: {
              KeyMetaData: {
                custom_field: 'custom value',
                owner: '0xaaadeed4c0b861cb36f4ce006a9c90ba2e43fdc2',
              },
            },
      }
```
There is also a rudimentary script provided, allowing for the easy update of metadata when appropriate. 

[https://github.com/unlock-protocol/unlock/tree/master/locksmith/scripts/metadataUpload](https://github.com/unlock-protocol/unlock/tree/master/locksmith/scripts/metadataUpload)