ClassBuilder's project file is a .json file. This .json file includes the details of the C++ class that you need to interact with.

The json file is an array of "Class Objects", which contain data such as the Name, classes it extends, fields, functions, and even virtual functions.

Here is a blank class object:
```
{
    "ClassName": "",
    "Extends": null,
    "Fields": [],
    "Functions": [],
    "Virtuals": []
}
```
There isn't enough information for ClassBuilder to generate the source code with this. We still need to fill out a name, as well as any fields, functions or virtuals.

To fill out a field, we can use this template:
```
{
    "Name": "",
    "Offset": "",
    "Type": {
        "TypeName": "",
        "TypeSize": 0
    }
}
```
Every field needs a name, offset and type. The offset field is always read in hex, 0x is not required, but is default. If a field is at 0xC, you'd write 'C', not '12'. The typename is the name of the type, or what you'd write for the code. ClassBuilder doesn't know the size of the type, so you have to provide that manually. The type size is required for ClassBuilder to properly align the fields in the class.

Functions are a feature ClassBuilder has that ReClass.NET doesn't provide.
```
{
    "Name": "",
    "Signature": "",
    "Parameters": [
        {
            "Name": "",
            "Type": ""
        }
    ],
    "Type": "",
    "Convention": ""
}
```
As of now, functions can only be located with a signature.

A class object may look like:
```
{
    "ClassName": "Actor",
    "Extends": null,
    "Fields": [
        {
			"Name": "LookingVec",
			"Offset": "140",
			"Type": {
				"TypeName": "Vector2<float>",
				"TypeSize": 8
			}
		},
		{
			"Name": "OnGround",
			"Offset": "1E0",
			"Type": {
				"TypeName": "bool",
				"TypeSize": 1
			}
		},
		{
			"Name": "WorldSource",
			"Offset": "368",
			"Type":{
				"TypeName": "class BlockSource*",
				"TypeSize": 8
			}
		}
    ],
	"Functions": [
        {
            "Name": "setRot",
            "Signature": "?? 89 ?? ?? ?? 57 48 83 ?? ?? 8B ?? ?? 48 8B ?? 48 81",
            "Parameters": [
				{
					"Name": "this",
					"Type": "Actor"
				},
                {
                    "Name": "rotation",
                    "Type": "Vector2<float>*"
                }
            ],
            "Type": "void",
            "Convention": "__thiscall"
        }
    ],
    "Virtuals": [
        {
            "Name": "getPos",
            "Offset": 15,
            "Parameters": [],
            "Type": "Vector3<float>*"
        }
    ]
}
```
This example was taken from the [Lunity](https://github.com/DisabledMallis/Lunity) project, which uses ClassBuilder in its compilation.