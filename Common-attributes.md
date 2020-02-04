# Common attributes

Many meta-model elements derive from _Software_Element_.<br />
It is an abstract element that defines the common attributes shared by all the software elements that inherit from it.

## Attributes

Name | Type | Description
---|---|---
_Name _| string of characters | Name of the Software_Element (should refer to its role).
_UUID _| string of characters | Universally unique identifier.
_Description _| string of characters | Description of the Software_Element.

## Rules

Rule ID | Rule description | Criticality
---|---|---
ELMT_1 | The _Name_ of any _Software_Element_ shall be fulfilled. | Error
ELMT_2 | The _Name_ of a _Software_Element_ is a string of characters. Allowed characters are a to z, A to Z, 0 to 9 and underscore. It shall start with a letter. | Error


