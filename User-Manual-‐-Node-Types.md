# Node Types

- [Classifiers](#classifiers)
    - [Class](#class)
    - [Data Type](#data-type)
    - [Interface](#interface)
- [Connections](#connections)
    - [Association](#association)
    - [Aggregation](#aggregation)
    - [Composition](#composition)
    - [Generalization](#genrealization)
    - [Realization](#realization)
- [Features](#features)
    - [Property](#property)
    - [Operation](#operation)
    - [Parameter](#parameter)
    - [Multiplicity](#multiplicity)
- [Other Nodes](#other-nodes)
    - [Comment](#comment)
    - [Enumeration](#enumeration)
    - [Primitive Type](#primitive-type)

## Classifiers

### Class

A class is a classifier which describes a set of objects that share the same features and semantics.

- **Name** - Name of the class. It cannot be empty and must be alphanumeric.
- **Abstract** - Toggles if the class is abstract.
- **Stereotype** - Definitions from [uml-diagrams.org](https://www.uml-diagrams.org/class.html#standard-class-stereotypes):
    - **Auxiliary** - Auxiliary is class that supports another more central or fundamental class, typically by implementing secondary logic or control flow. The class that the auxiliary supports may be defined either explicitly using a focus class or implicitly by a dependency relationship. Auxiliary classes are typically used for specifying the secondary business logic or control flow of components during design phase.
    - **Focus** - Focus is class that defines the core logic or control flow for one or more supporting classes. The supporting classes may be defined either explicitly using auxiliary classes or implicitly by dependency relationships. Focus classes are typically used for specifying the core business logic or control flow of components during design phase.
    - **Implementation Class** - The implementation of a class in some programming language (e.g., C++, Smalltalk, Java) in which an instance may not have more than one class. This is in contrast to UML class, for which an instance may have multiple classes at one time and may gain or lose classes over time, and an object may dynamically have multiple classes. An implementation class may realize a number of different types. The physical attributes and associations of the implementation class do not have to be the same as those of any classifier it realizes and the implementation class may provide methods for its operations in terms of its physical attributes and associations.
    - **Metaclass** - A class whose instances are also classes.
    - **Type** - Type is class that specifies a domain of objects together with the operations applicable to the objects, without defining the physical implementation of those objects. Type may have attributes and associations. Behavioral specifications for type operations may be expressed using, for example, activity diagrams. An object may have at most one implementation class, however it may conform to multiple different types.
    - **Utility** - Utility is class that has only class scoped static attributes and operations. As such, utility class usually has no instances.
- **Properties** - See [here](#property).
    - **Not shown properties** - Indicate that the class has not specified properties.
- **Operations** - See [here](#operation).
    - **Not shown operations** - Indicate that the class has not specified operations.

### Data Type

A data type is a classifier - similar to a class - whose instances are "identified only by their value". 

- **Name** - Name of the data type. It cannot be empty and must be alphanumeric.
- **Properties** - See [here](#property).
    - **Not shown properties** - Indicate that the class has not specified properties.
- **Operations** - See [here](#operation).
    - **Not shown operations** - Indicate that the class has not specified operations.

### Interface

An interface is a classifier that declares of a set of coherent public features and obligations.

- **Name** - Name of the interface. It cannot be empty and must be alphanumeric.
- **Properties** - See [here](#property).
    - **Not shown properties** - Indicate that the class has not specified properties.
- **Operations** - See [here](#operation).
    - **Not shown operations** - Indicate that the class has not specified operations.

## Connections

### Association

- **Name** - Name of the association. It cannot be empty.
    - **Label offset** - You can change the location where the name appears. Both coordinates needs to be numeric.
- **Show ownership** - A dot will appear to display the direction of the association.
- **Reversed** - Reverses the direction, so the ownership dot will apear on the other side.
- **End points**
    - **Name** - Name of the end point. It cannot be empty.
        - **Label offset** - You can change the location where the name appears. Both coordinates needs to be numeric.
    - **Navigability** - Definitions from [uml-diagrams.org](https://www.uml-diagrams.org/association.html?context=class-diagrams#navigability):
        - *Navigable* - End property of association is navigable from the opposite end(s) of association if instances of the classifier at this end of the link can be accessed efficiently at runtime from instances at the other ends of the link.
        - *Unnavigable* - Access from the other ends may or may not be possible, and if it is, it might not be efficient.
        - *Unspecified* - The default value.
    - **Multiplicity** - See [here](#multiplicity).

### Aggregation

- **End points**
    - **Name** - Name of the end point. It cannot be empty.
        - **Label offset** - You can change the location where the name appears. Both coordinates needs to be numeric.
    - **Multiplicity** - See [here](#multiplicity).

### Composition

- **Reversed** - Changes the direction of the composition.
- **End points**
    - **Name** - Name of the end point. It cannot be empty.
        - **Label offset** - You can change the location where the name appears. Both coordinates needs to be numeric.
    - **Multiplicity** - See [here](#multiplicity).

### Genrealization 

- **Reversed** - Changes the direction of the generalization.

### Realization

- **Reversed** - Changes the direction of the generalization.

## Features

### Property

- **Visibility** - Can be either:
    - *Public*,
    - *Private*,
    - *Protected*,
    - *Package*,
    - The default is *Unspecified*.
- **Name** - Name of the property. It cannot be empty and must be alphanumeric.
- **Type** - Type of the property. If it's set, it must be alphanumeric with brackets.
- **Default value** - Default value of the property. If it's set, it must be alphanumeric with brackets.
- **Static** - The name of the property will be underlined.
- **Derived** - The name of the property will start will `/` to indicate that its value is calculated.
- **Redefines** - Which inherited property is redefined.
- **Subsets** - The property is a subset of the given property within the same class or across related classes. This means that the instances contained in the subset property are always included in the superset property.
- **Modifiers** - Multiple can be selected, but it cannot be unique and nonunique in the same time.
    - *Id* - Property is part of the identifier for the class which owns the property.
    - *Readonly* - Property is read only.
    - *Unique* - Multi-valued property has no duplicate values.
    - *Nonunique* - Multi-valued property may have duplicate values .
    - *Sequence* - Property is an ordered bag,
    - *Union* - Property is a derived union of its subsets.
- **Multiplicity** - See [here](#multiplicity).

### Operation

- **Visibility** - Can be either:
    - *Public*,
    - *Private*,
    - *Protected*,
    - *Package*,
    - The default is *Unspecified*.
- **Name** - Name of the operation. It cannot be empty and must be alphanumeric.
- **Return type** - Return type of the operation. If it's set, it must be alphanumeric with brackets.
- **Static** - The name of the operation will be underlined.
- **Abstract** - The name of the operation will be italic. Static operations cannot be abstract.
- **Redefines** - Which inherited operation is redefined.
- **Properties** - Multiple can be selected:
    - *Query* - Does not change the state of the system.
    - *Ordered* - The values of the return operation are ordered. Needs multiplicity to be set.
    - *Unique* - The values returned by the operation have no duplicates. Needs multiplicity to be set.
- **Parameters** - See [here](#parameter).
- **Return multiplicity** - See [here](#multiplicity).

### Parameter

- **Name** - Name of the parameter. It cannot be empty and must be alphanumeric.
- **Type** - Type of the parameter. If it's set, it must be alphanumeric with brackets.
- **Default value** - Default value of the property. If it's set, it must be alphanumeric with brackets.
- **Direction** - Can be either: 
    - *In*,
    - *Out*,
    - *In-out*,
    - The default is *Unspecified*.
- **Properties** - Multiple can be selected, but the opposite pairs cannot be both active:
    - *Ordered*,
    - *Unordered*,
    - *Unique*,
    - *Nonunique*,
    - *Sequence*.
- **Multiplicity** - See [here](#multiplicity).

### Multiplicity

- **Lower** - Can be either a number, which is at least zero, or empty.
- **Upper** - Can be either a number, which is at least zero, a `*` or empty. It must be larger than the `Lower` value. 

If the upper value is not set, multiplicity will be ignored.

## Other Nodes

### Comment

- **Width** - Numeric value which describes how wide will the comment appear.
- **Comment** - The content of the comment box. Must not be empty.

### Enumeration

- **Name** - The name of the enumeration. It cannot be empty and must be alphanumeric.
- **Values** - None of the values can be empty and they all have to be alphanumeric.

### Primitive Type

- **Name** - The name of the type. It cannot be empty and must be alphanumeric.
