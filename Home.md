## Note: 
use unwrapSingleConstructors options appropriately while encoding a newtype (i.e type with single data constructor)
for example 

```
newtype Sample = Sample { name :: String, id :: Int }
```
setting unwrapSingleConstructors to true will encode Sample as
```
{ name : <>, id : <> } 
```
while setting unwrapSingleConstructors to false will encode Sample as 
``` 
{ tag : "Sample" 
, contents : { name : <>, id : <> }
}
```


