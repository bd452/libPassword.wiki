Custom passcodes are often used in tweaks, and are easily available to use in LibPassword.
The first step is to create an ObjC class that implements the LibPassDelegate, this can be done by adding
` : NSObject<LibPassDelegate>` to the end of your @interface. 

Example:

`@interface PassExtender : NSObject<LibPassDelegate>`



Then you need to add the method declarations for the LibPassDelegate in your interface, and then implement it in the class. 

A sample to add "hello" could be as follows:

    @implementation PassExtender
    -(BOOL)shouldAllowPasscode:(NSString*)password
    {
        if ([password isEqualToString:@"hello"])
            return YES;
    }
    @end


Of course, you can compare `password` to any string, such as the time, a user-defined passcode, etc. The LibPass code comes with a simple TimeCode tweak which demonstrates using both time and custom passcodes.