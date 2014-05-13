The implementation for unlocking is very simple. 

Bypass the passcode

`[[LibPass sharedInstance] unlockWithCodeEnabled:YES]`

Unlocked normally:

`[[LibPass sharedInstance] unlockWithCodeEnabled:NO]`