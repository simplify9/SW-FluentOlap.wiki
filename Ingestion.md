The Ingester is one of the plugins available for FluentOlap, and is included in this repository.

It utilizes the TypeMaps and data collection utilities, along with its own database provider system
to insert data into a database.

## Provider Model

The provider model is based on an interface `IDbProvider`, which anyone can write and plug into this
provider system. The provider needs to define a few methods, including the CREATE TABLE syntax,
along with a few others so that it can be used.
