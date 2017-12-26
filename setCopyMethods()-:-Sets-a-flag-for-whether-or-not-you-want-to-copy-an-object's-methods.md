By default, if you serialize an object, any methods (with their code) will _not_ be serialized with everything else.

If you _want_ to serialize the methods too, you can use this method _before_ serializing an object to copy the methods as well.

    var orvObjLib = new OrvObjLib(); // instantiate library object
    var serObj1, serObj2;

    orvObjLib.setCopyMethods(true);
    serObj1 = orvObjLib.serializeObj(exitingObj);  // copy any of object's methods

    orvObjLib.setCopyMethods(false); // switch the flag back!
    serObj2 = orvObjLib.serializeObj(exitingObj);  // don't copy any of object's methods