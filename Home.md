# Note: 
while deriving a `Encode` instance for a Data type 
```
instance decodeDataType :: Decode DataType where 
    decode = genericDecode (defaultOptions {unwrapSingleConstructor = true / false}) 
```

