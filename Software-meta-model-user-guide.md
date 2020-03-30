1. [Introduction](#Introduction)
2. [Common attributes](#Common_attributes)
3. [Data type meta-model](#Data_type_meta_model)
4. [Physical software architecture meta-model](#PSWAMM)
5. [Software detailed design meta-model](#SDDMM)

# Introduction <a name="Introduction"/> 

## Software meta-model purpose

The software meta-model is intended to be used by software architects and software developers to efficiently design an embedded software.
The meta-model is split in several parts&#x202f;:<br />
&emsp;&mdash;&#x2005;the software data type meta-model&#x202f;;<br />
&emsp;&mdash;&#x2005;the physical software architecture meta-model&#x202f;;<br />
&emsp;&mdash;&#x2005;the software detailed design meta-model.

It is a design meta-model (different from an implementation meta-model). It means that the meta-model is framework and programming language independant.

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
_Name_ | string of characters | Name of the _Software_Element_ (should refer to its role).
_UUID_ | string of characters | Universally unique identifier.
_Description_ | string of characters | Description of the _Software_Element_.

## Rules

Rule ID | Rule description | Criticality
---|---|---
ELMT_1 | The _Name_ of any _Software_Element_ shall be fulfilled. | Error
ELMT_2 | The _Name_ of a _Software_Element_ is a string of characters. Allowed characters are a to z, A to Z, 0 to 9 and underscore. It shall start with a letter. | Error
ELMT_3 | The _UUID_ of any _Software_Element_ shall be fulfilled. | Error
ELMT_4 | The _UUID_ of a Software_Element shall follow the universally unique identifier definition within ISO/IEC 9834-8:2008. | Error
ELMT_5 | The Description of a Software_Element shall be fulfilled. | Warning
ELMT_6 | The Children of a given Software_Element shall have unique Name. | Error

## Usage with Rhapsody

The _Name_ of a _Software_Element_ is the name of the Rhapsody element.

The _UUID_ of a _Software_Element_ is the GUID of the Rhapsody element. It should not be modified manually by the Rhapsody user.

The _Description_ of a _Software_Element_ is set using the "Description" tab of the "Features" panel of any Rhapsody element.

# Data type meta-model <a name="Data_type_meta_model"/>

## Data_Type

_Data_Type_ is introduced to classify data in order to specify which type of value it has and what type of mathematical, relational or logical operations can be applied to it.
_Data_Type_ is an abstract element that gathers all kinds of data types available within the software meta-model.

### Attributes

No specific attributes (only inherited from _Software_Element_).

### Rules

Rule ID | Rule description | Criticality
---|---|---
TYP_1 | A _Software_Element_ that have the _Base_Data_Type_Ref_ attribute shall reference a _Data_Type_. | Error

## Basic_Types

The software meta-model provides pre-defined basic data types which represent the types that any micro-controller could natively handle.

### Usage with Rhapsody

All the basic types are available within the Rhapsody profile Software_Data_Type_Metamodel.

## Enumerated_Data_Type

_Enumerated_Data_Type_ allows to model a classifier used to represent non-numerical data which can take a finite number of values (such as mode, state, etc.). The values an Enumerated_Data_Type can take are modeled using _Enumerated_Data_Type_Enumeral_.

## Array_Data_Type

## Physical_Data_Type

## Structured_Data_Type

# Physical software architecture meta-model <a name="PSWAMM"/> 

## PSWA_Package

## Client_Server_Interface

## Event_Interface

## Component_Type

## Component_Operation

## Provider_Port

## Requirer_Port

## Root_Software_Composition

## Component_Prototype

## Assembly_Connector

# Software detailed design meta-model <a name="SDDMM"/> 

## SDD_Package

## Implementation_File

