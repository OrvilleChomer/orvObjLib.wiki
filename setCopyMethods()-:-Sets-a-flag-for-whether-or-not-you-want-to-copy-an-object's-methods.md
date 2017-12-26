By default, if you serialize an object, any methods (with their code) will _not_ be serialized with everything else.

If you _want_ to serialize the methods too, you can use this method _before_ serializing an object to copy the methods as well.

    var orvObjLib = new OrvObjLib(); // instantiate library object
    var serObj;

    orvObjLib.setCopyMethods(true);