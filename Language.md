**📖 Table of Contents**
1. [ER2CDS Model](#er2cds-model)
2. [Entity](#entity)
3. [Attributes](#attributes)
4. [Relationship](#relationship)
<br />	

## ER2CDS Model
ER2CDS models are specified in `.er2cds` files with the `er2cds` keyword and a model name. After the header follows the specification of the model elements (i.e. entities and relationships).

## Entity
An entity includes a `name` and an optional `alias`, as well as [attributes](https://github.com/borkdominik/ER2CDS/wiki/Language#attributes) within curly braces.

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

## Attributes

```java
// Classifiers
attr
key attr
no-out attr

// Datatype
attr : CHAR

// Alias
attr : CHAR as Attribute
```

### Classifiers
| Classifier  | Description                               |
| ----------- | ----------------------------------------- |
| `none`      | Simple                                    |
| `key`       | Key attributes                            |
| `no-out`    | Used for modeling; not part of CDS output |

### Datatypes
| Datatype    | Description                                    |
| ----------- | ---------------------------------------------- |
| `DEC`       | Calculation/amount field                       |
| `INT1`      | Single-byte integer                            |
| `INT2`      | Two-byte integer                               |
| `INT4`      | Four-byte integer                              |
| `CURR`      | Currency field                                 |
| `CUKY`      | Currency key                                   |
| `QUAN`      | Quantity                                       |
| `UNIT`      | Unit                                           |
| `FLTP`      | Floating point number                          |
| `NUMC`      | Numeric text                                   |
| `CHAR`      | Character                                      |
| `LCHR`      | Long Character                                 |
| `STRG`      | String of variable length                      |
| `RSTR`      | Byte string of variable length                 |
| `DATS`      | Date                                           |
| `ACCP`      | Accounting period YYYYMM                       |
| `TIMS`      | Time HHMMSS                                    |
| `RAW`       | Byte string                                    |
| `LRAW`      | Long byte string                               |
| `CLNT`      | Client                                         |
| `LANG`      | Language                                       |
| `D16D`      | Decimal Floating Point Stored as Binary Number |
| `D16R`      | Decimal Floating Point Stored as Binary Number |
| `D34D`      | Decimal Floating Point Stored in BCD Format    |
| `D34R`      | Decimal Floating Point Stored as Binary Number |
| `INT8`      | 8-Byte Integer                                 |
| `PREC`      | Two-byte integer                               |
| `SSTR`      | Character String                               |