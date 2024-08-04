**📖 Table of Contents**
1. [ER2CDS Model](#er2cds-model)
2. [Entity](#entity)
3. [Attribute](#attribute)
4. [Relationship](#relationship)
<br />	

## ER2CDS Model
ER2CDS models are specified in `.er2cds` files with the `er2cds` keyword and a model name. After the header follows the specification of the model elements (i.e. entities and relationships).

## Entity
An entity includes a `name` and an `alias`, as well as [attributes](https://github.com/borkdominik/ER2CDS/wiki/Language#attributes) within curly braces.

```java
// Entity with Alias
entity withAlias {
   alias Alias
}

// Entity with Attributes
entity withAttributes {
   key attr1 : CHAR
   attr2 : CHAR
}
```