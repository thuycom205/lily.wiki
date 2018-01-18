## How to make the radio box and checkbox
https://stackoverflow.com/questions/43635200/how-to-create-radio-buttons-in-objective-c
## MutableArray

`NSMutableArray *myNewArray = [[NSMutableArray alloc]init];`
`myNewArray = [NSMutableArray arrayWithArray:myOldArray];`


`NSArray *myStandardArray = [[NSArray alloc]init];`
`myStandardArray = [NSArray arrayWithArray:myMutableArray];`
***

for (id obj in myArray) {
    // Generic things that you do to objects of *any* class go here.

    if ([obj isKindOfClass:[NSString class]]) {
        // NSString-specific code.
    } else if ([obj isKindOfClass:[NSNumber class]]) {
        // NSNumber-specific code.
    }
}


``
NSArray *myColors;
int i;
int count;

myColors = [NSArray arrayWithObjects: @"Red", @"Green", @"Blue", @"Yellow", nil];
count = [myColors count];

for (i = 0; i < count; i++)
        NSLog (@"Element %i = %@", i, [myColors objectAtIndex: i]);