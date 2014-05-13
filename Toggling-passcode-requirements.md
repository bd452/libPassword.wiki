Toggling the code is similar to other implementations

Toggle the code requirements:

`[[libPass sharedInstance] togglePasscode];`

To manually set the toggle state:

`[[libPass sharedInstance] setPasscodeToggle:YES]`

To fetch the current state of the toggle (it returns a boolean):

`[[libPass sharedInstance] toggleValue]`