# Introduction to GAMA Java API

This introduction to the Java API is dedicated to programmers that want to participate to the java code of GAMA. The main purpose is to describe the main packages and classes of the API to makes it simple to find such crucial information such as: how GAMA create containers, agent and geometries, how exceptions and log are manage, how java code maintain Type safety, etc. 

##  Factories

### Container factories
1. GamaListFactory : factory to create list of different type (see https://github.com/gama-platform/gama/blob/master/msi.gama.core/src/msi/gama/util/GamaListFactory.java) 
2.

### Geometry factory
Gama geometry is based on the well established Jstor geometric library, while geographic aspect are handle using GeoTools library
1.Spatial.Creation : provide several static method to initialize geometries
2.

## Spatial

The Spatial class provide several static access to the main methods to create, query, manipulate and transform geometries

### Operators : union, intersection, minus and other cross geometry operations

### Queries : closest, distance, overlapping and other relative spatial relationship
Transpositions : enlarge, transpose, rotate, reduce and other specific transposition (like triangulation, squarification, etc.)

### Punctal : operations relative to point

## Type

IType : The main class to manipulate GamaType (main implementation of IType) is Types, that provide access to most common type manipulated in Gama

Opérateur de cast: Types.get(class)

## Scope

One of the main concept of Gama. It encapsulate the current agent you are working on. It enable to pass through computational chain, the agent and the context it is in from one operation to another. See [IScope](DevelopingIScope) dedicated page.

## Exception

GamaRuntimeException

## Debug

Benchmark and also static debug (?)

## Test

There is Gaml primitives and statement to define test:

test "Operator + (1)" {
	assert (circle(5) + 5).height with_precision 1 = 20.0;
	assert (circle(5) + 5).location with_precision 9 = (circle(10)).location with_precision 9;
}

Everything can be made using Java Annotation (translated to Gaml test) : 

examples = { @example (value="...",equals="..." )  }
test = {« ..."} / don’t forget to turn test arg of examples to false

# Core package: msi.gama.core

Main plugin of the GAMA Platform that define the core functionalities together with most Gaml operators

### Metamodel
***
### Ouputs
***
### Util
***
### Operators
The packages where you can find all the operators defined in the core of Gama 