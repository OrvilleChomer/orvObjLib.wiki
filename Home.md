This JavaScript Library is focused on working with JavaScript objects to do things that are (as of yet) _not_ built into the the JavaScript language.

Currently it allows you to serialize and deserialize Js Objects and Arrays. "What?" you say. "JavaScript already does that!"
It does, if there is no _circular references_, if there are no multiple properties pointing to the same object or array.

* This library allows you to serialize these sorts of object without any problems, and then convert them back to their original form.
* It does not add anything extra to the _original_ or the _copy_.
* It can optionally serialize any of an object's methods.
* It does all this through the input object's entire object hierarchy. 


[API List](https://github.com/OrvilleChomer/orvObjLib/wiki/API-List) - Get a breakdown of this library's API.


**Serialized Object Contents**
dddd

Deserialized Object Contents
