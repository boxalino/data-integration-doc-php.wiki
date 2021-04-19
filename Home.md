This repository is used as reference for the Boxalino Data Integration Data Structure requirements https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/252280881/Data+Structure

## Structure

### Doc: Document schema
Each content type (product, order) is exported as a document (ex: doc_product, doc_user, doc_order, etc). The document has fields and other references schemas.

1. In the [Doc](https://github.com/boxalino/data-integration-doc-php/tree/master/src/Doc) folder are located the document schemas, as described in the official documentation.

2. Each doc type has a Doc<Type>AttributeTrait.php file (ex: [DocProductAttributeTrait](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Doc/DocProductAttributeTrait.php)) which will describe the type`s attributes (single value, multi value, boolean, numeric, group-by properties, etc)

3. In the [Schema](https://github.com/boxalino/data-integration-doc-php/tree/master/src/Doc/Schema) directory are mapped the [Refferences Schema Types](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/254050518/Referenced+Schema+Types).

4. All fields & properties are available as constants in the [DocSchemaInterface](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Doc/DocSchemaInterface.php).

5. Integration use-cases for the most-common data structures (localized strings, etc) are available in the [DocSchemaIntegrationTrait](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Doc/DocSchemaIntegrationTrait.php)

### Generator
As the folder name implies, in the [Generator folder](https://github.com/boxalino/data-integration-doc-php/tree/master/src/Generator) are the document generator helper classes.

1. The document generator is under the <type>/Doc.php class (ex: [Generator/Product/Doc](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Generator/Product/Doc.php))
2. Each document generator class is dynamically transformed toObject() or toArray(). The [GeneratorHydrator trait](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Generator/GeneratorHydratorTrait.php) provides a global implementation.

### Service
For the purpose of other frameworks integration (Magento2, Shopware6, etc), the [Service](https://github.com/boxalino/data-integration-doc-php/tree/master/src/Service) will provide a generic strategy. 

