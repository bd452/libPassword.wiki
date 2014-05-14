The implementation for unlocking is very simple. 

Bypass the passcode

`[[LibPass sharedInstance] unlockWithCodeEnabled:NO]`

Unlocked normally:

`[[LibPass sharedInstance] unlockWithCodeEnabled:YES]`