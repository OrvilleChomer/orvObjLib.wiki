Not to be confused with the parse() method. Though the parse method _does_ use this method!

Takes the JSON string created from a _serialized_ object and creates a _deserialized_ object.

A _deserialized_ object will have an _output_ property. This property will contain an exact copy of the original object.

    var orvObjLib = new OrvObjLib();
    var deserializedObj = orvObjLib.deserializeJsonString(sJSON);

Back to [API List](https://github.com/OrvilleChomer/orvObjLib/wiki/API-List) 