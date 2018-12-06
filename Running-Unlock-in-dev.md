This is a guide to help run Unlock's web application for development on a local machine.
This was initially built and tested on an OS X machine and was reported to work on Linux as well. 

# Architecture

There are 2 components which need to run independently in order for the full application to work:
1. the Dapp (consider this as a "source of truth" datastore) 
2. React application

# Fast track

When running `npm run dev` in , we have a command which will first start an Ethereum node (ganache), deploy the smart contract (using truffle) and then start the Next.js application.

You should then be able to go to  and interact with the application.

# Manually

[TK]