This method works just like JSON.stringify(). With one exception though: It WORKS on objects and arrays that contain circular references!

Note that the JSON string this generates cannot simply be passed into the JSON.parse() method and be expected to work! You will need to use _this_ library's parse() method instead!

    var orvObjLib = new OrvObjLib();
    var sJSON = orvObjLib.stringify(existingObj);


Back to [API List](https://github.com/OrvilleChomer/orvObjLib/wiki/API-List)