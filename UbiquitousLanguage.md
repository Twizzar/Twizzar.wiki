# Ubiquitous Language

## SUT

System Under Test

## DOC

Depended On Component

## DOC References

[DOC](#DOC) with a reference type

## DOC-Interface / Interface DOCs

[DOC](#DOC) has an interface as its type

## Concrete types

A type that is neither abstract nor an interface. Can be a class or a primitive type.

## largest constructor

The one with the most parameters

## basic types / DOC Base types

All numeric [base types](#Base-Type-/-Basistype) + String + Char

## System Default Configuration

The default configuration is used when the user hasn't specified a custom one.

## Mock Object

An object that provides a predefined return for certain function calls with specific passed values. A mocking framework is usually used to create the mock object. A placeholder for the real object.

## resolve

Creating an instance of a type.

## Project

Visual Studio project

## configuration kind

How the type is [resolved](#resolve) (Mock, concrete type, etc.)

## Fixture Item Kind

The type of FixtureItem, determines how the object is [resolved](#resolve). Possible options are:

- Class
- Interface
- BaseType

## Type

The type of an object.

## ctorParameters

All constructor ([ctor](#ctor)) parameters.

## full qualified Name

The unique full type name.

## spy

An object that logs calls and passed values and returns them if needed.

## access modifier

public, private, protected, internal, protected internal, private protected

## Design Time

During the AddIn time. When the developer is programming in VS. In other words, development time.

## Source Test Code

Code written by the user to test their application.

## ctor

Constructor of a class.

See also [ctorParameters](#ctorParameters)

## Runtime

Runtime environment in which the unit test is executed.

## Nullable Types

Of type System.Nullable where T is a base type.

## Base Type

All base types have a value and can be configured as unique. Base types only have a value and no members. All numeric basic types plus string and char are considered base types.

## Numeric Basic Types

|                                       |                           |
| ------------------------------------- | ------------------------- |
| Signed integral                       | sbyte, short, int, long   |
| Unsigned integral                     | byte, ushort, uint, ulong |
| IEEE binary floating-point            | float, double             |
| High-precision decimal floating-point | decimal                   |

## unique

A generated value is considered unique if it avoids duplicates for as long as possible. For example, for a byte, the first duplicate would be created after the 256th generated value.

## Configuration

Configuration settings that can be set up for specific [types](#Type). Each type has a configuration that determines what value this [type](#Type) takes. The value can be determined constantly or dynamically (e.g., random number). A configuration can be applied globally to a [type](#Type), or specifically if a name is given. See also System default Config, User Default Config, User Named Config

## User Config

[Configuration](#Configuration) A user can edit the [configuration](#Configuration) by overwriting the default configuration with their settings. For details, see User Default Config, User Named Config

## Fixture

SUT and all associated [DOCs](#DOC). A fixture can contain multiple FixtureItems.

## FixtureItem

Clearly defined by a [Fixture](#Fixture) ID. All identical FixtureItems are [resolved](#resolve) with the same [configuration](#Configuration), but are not of the same instance unless defined as a singleton.

## FixtureItemDefinition

Contains all information needed to resolve a [FixtureItem](#FixtureItem).

## FixtureItemDefinitionNode

Defines a node in the [FixtureItemDefinition](#FixtureItemDefinition) and can have references to further FixtureItemDefinitionNodes. They form a hierarchy where, if all references are resolved from the first node (the root), you get all the information needed to resolve the FixtureItem.

## Fixture ID

Describes a [configuration](#Configuration) name, the associated type, and the [project name](#Project). Thus, a [FixtureItem](#FixtureItem) can be clearly identified.

## System Default

The default settings used when no User Named Config and no User Named Config is defined for a User Named Config.

## User Named Config

The user can name specific [FixtureItems](#FixtureItem) and make a custom [configuration](#Configuration) specifically for this [FixtureItem ID](#FixtureItem-ID). The resulting [configuration](#Configuration) identified by Fixture ID with a non-empty name is called User Named Config.

## User Default Config

The user can adjust the [System Default](#System-Default) for a specific type. The [configuration](#Configuration) identified by the type is called User Default Config. This is used for [FixtureItems](#FixtureItem) with this type for which no User Named Config is defined.

## Query

A service that queries and returns a data model without changing the data. No methods for adding, changing, or deleting are offered.

## Factory

Knows how a new object must be created.

## FixureItemPanel

(Image description: A UI panel with three columns: MemberName, Value, and Type)

## Value Column

Middle column of the UI where [configurations](#Configuration) can be entered. See [FixureItemPanel](#FixureItemPanel)

## MemberName Column

Left column where members are displayed and can be navigated via a TreeView. [FixureItemPanel](#FixureItemPanel)

## Type Column

Right column where the [types](#Type) of the corresponding row are displayed. [FixureItemPanel](#FixureItemPanel)

## Builder / Item Builder

The ItemBuilder creates a [FixtureItem](#FixtureItem) and all [DOCs](#DOC). It can be further configured through a [Fluent Interface](#Fluent-Interface) as in the Builder Pattern.

```csharp
var car = new ItemBuilder()
    .With(p => p.NumberOfSeats.Value(4))
    .Build();
```

## Fluent Interface

A method for designing object-oriented APIs based on method chaining.

## Custom Builder

Inherits from the [Item Builder](#Builder-/-Item-Builder) and describes a builder that has already been pre-configured in the constructor. For example, a RedCarBuilder can be created.

```csharp
class RedCarBuilder : ItemBuilder
{
    public RedCarBuilder()
    {
        this.With(p => p.Color.Value(Colors.Red))
    }
}
```

## ItemScope

The ItemScope contains information about the created [FixtureItem](#FixtureItem). For example, [DOC](#DOC) instances can be read out.

```csharp
var (car, scope) = new ItemBuilder()
    .BuildWithScope();
var engine = scope.Get(path => path.Engine);
```

## Source Generator

Our Analyzer is meant by Source Generator, which is used for generating [paths](#Paths).

## Paths

Paths are a construct for uniquely determining all [Members](#Member) + [descendants Members](#descendants-Members) of a [FixtureItem](#FixtureItem). They are separated by `.`. For a `Car` class with a property `MyEngine` of the class `Engine`, where this class again has a property named `Cylinder`, the path to the member Cylinder looks like this: `MyEngine.Cylinder`. All paths are always relative to their [FixtureItem](#FixtureItem). If the Fixture Item were the `Engine` class, then the path to Cylinder would only look like this: `Cylinder`.

**Special paths**

For constructor parameters: `Ctor.ParamName`
For methods: `MethodName_MethodReturnType`

## Member

The following constructs of a class or struct are referred to as members:

- Fields
- Properties
- Constructor parameters
- Methods
- Index operators
- Operator overloads

## Parent Member

The Parent Member is the member that is hierarchically the predecessor of this class in the dependency tree.

## Child Members

Child Members are all members from the hierarchical successor of these classes in the dependency tree.

## ancestors Members

Are recursively the [Parent Member](#Parent-Member) and the Parent Member of this Parent Member.

## descendants Members

Are recursively the [Child Members](#Child-Members) and all Child Members of the Child Members.

## Code Behind File

Is the file in which our [Custom Builders](#Custom-Builder) are stored.

## Sequence

A Sequence is anything that inherits from `IEnumerable`. Often used in the code to describe the return value of `IEnumerable`.

## Test Doubles

See also:
* http://xunitpatterns.com/Mocks%2c%20Fakes%2c%20Stubs%20and%20Dummies.html
* http://xunitpatterns.com/Test%20Double.html

## [Dummy](http://xunitpatterns.com/Dummy%20Object.html)

Used when a parameter is needed for the tested method but without actually needing to use the parameter.

## [Fake](http://xunitpatterns.com/Fake%20Object.html)

Used as a simpler implementation, e.g. using an in-memory database in the tests instead of doing real database access.

## [Test Spy](http://xunitpatterns.com/Test%20Spy.html)

Used for verifying "indirect output" of the tested code, by asserting the expectations afterwards, without having defined the expectations before the tested code is executed. It helps in recording information about the indirect object created.

Here we can use Moq or NSubstitute.

## [Mock](http://xunitpatterns.com/Mock%20Object.html)

Used for verifying "indirect output" of the tested code, by first defining the expectations before the tested code is executed.

Here we can use Moq or NSubstitute.

## [Test Stub](http://xunitpatterns.com/Test%20Stub.html)

Used for providing the tested code with "indirect input".