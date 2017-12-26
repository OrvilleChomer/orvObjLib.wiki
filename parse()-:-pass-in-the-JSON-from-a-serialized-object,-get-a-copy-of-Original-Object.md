This method works much like the JSON.parse() method. The difference is that the JSON string being passed in must be a JSON version of our _serialized object_.

    var orvObjLib = new OrvObjLib();
    var sJSON = orvObjLib.stringify(existingObject);   // make JSON string
    var objCopy = orvObjLib.parse(sJSON);              // make a new JavaScript object from JSON string