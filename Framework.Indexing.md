The Indexing module is part of the Framework layer and exposes the following functionalities:

* *Search:* Exposes an API for domain modules to search across the entire solution and return results in a uniform way.
* *Query expansion:* Domain modules can register query providers for the indexing module which allows the modules to expand a query to include the content types for the domain module.
* *Search result formatting:* Domain modules can register search result providers which formats search results according the domain module content.

The Indexing module allows the separation of search from the domain modules providing the content using the Inversion of Control pattern.
