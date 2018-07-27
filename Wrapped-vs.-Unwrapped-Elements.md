Typically, the only reason you need to UnwrapElement is if you want access to the underlying Revit API calls themselves (And bare in mind you’ll have to wrap them up again if so for the Dynamo context to understand them).

## Example:
In the example below, we do not ```UnwrapElement()```. This gives us access to the Dynamo calls on the object (i.e the Wall is wrapped up into a Dynamo thing).

![](https://github.com/Amoursol/dynamoPython/blob/master/images/wrappedUnwrapped01.JPG)

### Wrapped Wall

If we UnwrapElement(wall) then this gives us access to the Revit API calls we can make upon the object (i.e the Wall is unwrapped).

### Unwrapped Wall

![](https://github.com/Amoursol/dynamoPython/blob/master/images/wrappedUnwrapped02.JPG)

You can see the variance in the number count and calls themselves.