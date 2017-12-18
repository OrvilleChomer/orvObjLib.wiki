This method does a deep cloning of JavaScript object or array.

**Code Example #1** 
    
    /*******************************************************************
        Make a deep cloned copy of _existingObj_
        This new objects will duplicate the same circular reference
        patterns that the original had!

        Any methods that the original with NOT be copied into the new
        object!
     ******************************************************************/
    var orvObjLib = new OrvObjLib(); // instantiate library object
    var newObj = orvObjLib.cloneObj(existingObj);