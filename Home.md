Welcome to the suaTesting wiki!

# MOBILE APP LINK SCHEMA

General in-app schema handling should follow this guideline:

With action but no data:

`biocoded://[action]/[domain]` 

With action and relevant data:

`biocoded://[action]/[domain]/[action-data]`
  
  
**Each domain and action-data parameter is URL-encoded!!!**  


Special case: if application can listen to external events (like SMS receive/parse) it can fetch URL and parse it. This is wanted on device activation and user register confirmation screens.

## Initial configuration of an application (Private server)

**Precondition**: application is un-configured and user is not logged-in. Else this step is ignored.

`biocoded://configure-domain/[domain]` - configures application with this domain as the `PRIVATE SERVER.`

  - e.g. [biocoded://configure-domain/onyx.biocoded.com](biocoded://configure-domain/onyx.biocoded.com)
  - - e.g. [biocoded://configure-domain/int](biocoded://configure-domain/biocoded.int.biokoda.com:40443)

## Activate device

**Precondition**: device is in *activation* phase. Else this step is ignored.

`biocoded://activate/[domain]/[activation-token]` - activates the device.

  - e.g. [biocoded://activate/onyx.biocoded.com/test](biocoded://activate/onyx.biocoded.com/test)
  - - e.g. [biocoded://activate/biocoded.int.biokoda.com/test](biocoded://activate/biocoded.int.biokoda.com/test)

## Login

**Precondition**: device is wiped, or there is no session key, but username and server from link matches biocoded id and server on device. Else this step is ignored.

`biocoded://login/[domain]/[username]` - connect to server and prefill username field  
`biocoded://login/[domain]/[username]/[auth-token]` - logs user in 

  - e.g. [biocoded://login/onyx.biocoded.com/test44](biocoded://login/onyx.biocoded.com/test44)
  - e.g. [biocoded://login/onyx.biocoded.com/test44/test44](biocoded://login/onyx.biocoded.com/test44/test44)
  - - e.g. [biocoded://login/biocoded.int.biokoda.com/tino/Tino123](biocoded://login/biocoded.int.biokoda.com/tino/Tino123)

## Add new contact

**Precondition**: user is logged in and device is activated. Else this step is ignored.

`biocoded://invite/[domain]/[biocoded-id]` - send invite to that user

  - e.g. [biocoded://invite/onyx.biocoded.com/test45](biocoded://invite/onyx.biocoded.com/test45)
  

## Call user

**Precondition**: User is logged in and device is activated. Else this step is ignored.

`biocoded://call/[domain]/[biocoded-id]` - start call with that user

  - e.g. [biocoded://call/onyx.biocoded.com/test45](biocoded://call/onyx.biocoded.com/test45)
  - e.g. [biocoded://call/biocoded.int.biokoda.com/brane_test_1](biocoded://call/biocoded.int.biokoda.com/brane_test_1)

## Send message to user

**Precondition**: User is logged in and device is activated. Else this step is ignored.

`biocoded://message/[domain]/[biocoded-id]` - send new message to that user

  - e.g. [biocoded://message/onyx.biocoded.com/test45](biocoded://message/onyx.biocoded.com/test45)

[biocoded://login/onyx.biocoded.com/test44](biocoded://login/onyx.biocoded.com/test44)
  
  
  

