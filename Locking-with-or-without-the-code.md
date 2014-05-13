The implementation for locking is fairly straightforward. You just copy/paste the following code wherever you want the phone to lock.

Locked with the code:

`[[libPass sharedInstance] lockWithCodeEnabled:YES]`

Locked without the code:

`[[libPass sharedInstance] lockWithCodeEnabled:YES]`