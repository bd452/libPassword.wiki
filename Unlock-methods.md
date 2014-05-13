The implementation for unlocking is very simple. 

Bypass the passcode

`[[libPass sharedInstance] unlockWithCodeEnabled:YES]`

Unlocked normally:

`[[libPass sharedInstance] unlockWithCodeEnabled:NO]`