# to produce build error
* you must check target of build error.does it located at Test Target?If this file does not need test on Test Target,you should get rid of it from Test Target.

# extension
for example you want to add function at uiviewcontroller.
But you can't edit uiviewcontroller.And it is troublesome to create function on extended uiviewcontroller.
this code is example of extension.
```
extension NSDictionary{
    func urlEncodedString() -> String {
        
        var parts:NSMutableArray = NSMutableArray()
        for key in self.allKeys {
            
            let sKey = key as String
            let value:String = self.objectForKey(key) as String
            let eValue = value.stringByAddingPercentEscapesUsingEncoding(NSUTF8StringEncoding)!
            var part:String! = (sKey+"="+eValue) as String!
            parts.addObject(part)
        }
        return parts.componentsJoinedByString("&")
    }
}
```
above code is extension of nsdictionary.
you can use it as function of nsdictionary. 

# to get rid of space at uitableview header which is uitableview with grouped

# to fix space uitableview sepalator

# to pay attention to autolayout
* you should create @1x size parts.
* you should not think what main storyboard size is correct.

# what is extension 

# what is delegate

# how to check memory

# not to be able to parse data from connection
 

