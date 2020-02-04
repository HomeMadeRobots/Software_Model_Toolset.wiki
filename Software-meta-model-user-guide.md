1. [Introduction](#Introduction)
2. [Common attributes](#Common_attributes)

# Introduction <a name="Introduction"/> 

## Software meta-model purpose

The software meta-model is intended to be used by software architects and software developers to efficiently design an embedded software.
The meta-model is split in several parts&#x202f;:<br />
&emsp;&mdash;&#x2005;the software data type meta-model&#x202f;;<br />
&emsp;&mdash;&#x2005;the physical software architecture meta-model&#x202f;;<br />
&emsp;&mdash;&#x2005;the software detailed design meta-model.

### Data type meta-model

The data type meta-model is intended to be used to design any part of an embedded software.

### Physical software architecture meta-model

The physical software architecture meta-model (PSWAMM) provides meta-classes that fit physical software architecture basic concepts.

It depends on the data type meta-model.

The PSWAMM is intended to be as simple as possible, abstract and independent from implementation (framework or language).

### Software detailed design meta-model

The software detailed design meta-model is intended to be used to design the internal behavior of a software component.
It depends on the data type meta-model and the physical software architecture meta-model.

## Meta-model construction

The software meta-model is a subset of UML, specialized with stereotypes that fit software engineering concepts.

The software meta-model is available with the Rhapsody UML modeler tool.

An element of the software meta-model is the combination of a basic UML element associated to a stereotype. The stereotype allows to specialize the basic UML element by&#x202f;:<br />
&emsp;&mdash;&#x2005;giving a new name related to software engineering&#x202f;;<br />
&emsp;&mdash;&#x2005;adding some attributes.

It also allows to easily parse a model with tools (for metrics computations, consistency checks, transformations, etc.) and provide specific icons for the modeling tool (Rhapsody).

# Common attributes <a name="Common_attributes"/> 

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

