This repository is used as reference for the Boxalino Data Integration Data Structure requirements https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/252280881/Data+Structure

## Structure

### A. Doc: Document schema
Each content type (product, order) is exported as a document (ex: doc_product, doc_user, doc_order, etc). The document has fields and other references schemas.

1. In the [Doc](https://github.com/boxalino/data-integration-doc-php/tree/master/src/Doc) folder are located the document schemas, as described in the official documentation.

2. Each doc type has a Doc<Type>AttributeTrait.php file (ex: [DocProductAttributeTrait](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Doc/DocProductAttributeTrait.php)) which will describe the type`s attributes (single value, multi value, boolean, numeric, group-by properties, etc)

3. In the [Schema](https://github.com/boxalino/data-integration-doc-php/tree/master/src/Doc/Schema) directory are mapped the [Refferences Schema Types](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/254050518/Referenced+Schema+Types).

4. All fields & properties are available as constants in the [DocSchemaInterface](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Doc/DocSchemaInterface.php).

5. Integration use-cases for the most-common data structures (localized strings, etc) are available in the [DocSchemaIntegrationTrait](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Doc/DocSchemaIntegrationTrait.php)

### B. Generator : Document Generator
As the folder name implies, in the [Generator folder](https://github.com/boxalino/data-integration-doc-php/tree/master/src/Generator) are the document generator helper classes.

1. The document generator is under the `Type`/Doc.php class (ex: [Generator/Product/Doc](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Generator/Product/Doc.php))
2. Each document generator class is dynamically transformed toObject() or toArray(). The [GeneratorHydrator trait](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Generator/GeneratorHydratorTrait.php) provides a global implementation.

### C. Service
For the purpose of other frameworks integration (Magento2, Shopware6, etc), the [Service](https://github.com/boxalino/data-integration-doc-php/tree/master/src/Service) will provide a generic strategy. 

The strategy is layered up on the following elements:
1. [**Integration Handler Interface**](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Service/Integration/IntegrationHandlerInterface.php)
 * has awareness of the integration mode (full, delta, instant)
 * has awareness of the integration type (product, order, user, etc)
 * manages the provided document handlers (addHandler(DocHandlerInterface $handler) & getHandlers()) (ex: for product integration, the doc_language, doc_attribute, doc_attribute_value is required as well. [sample for SW6 DI](https://github.com/boxalino/rtux-integration-shopware/blob/3.0.0/src/Resources/config/services/di/product-console.xml#L27) )

> This is the highest level for the DI strategy. For example,there is an interface to be declared as a service for every integration type&mode: product integration handler (full), product **delta** integration handler, product **instant** integration handler. 

> There are helper interfaces & traits provided for [every integration mode](https://github.com/boxalino/data-integration-doc-php/tree/master/src/Service/Integration/Mode) 

2. [**Document Handler Interface**](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Service/Integration/Doc/DocHandlerInterface.php)
The document handler is able to:
 * `getDocType():string` - identifies the document type (product, order, etc)
 * `getDocSchemaGenerator():DocGeneratorInterface` - get the document generator schema (level B)
 * `addDocLine(DocGeneratorInterface $doc) : void` - add new document lines based on the document generator
 * `getDocContent():string` - get the document content as it is meant to be exported in the JSONL format
 * `addPropertyHandler(DocSchemaPropertyHandlerInterface $propertyHandler)` - use handlers for every property source management (ex: for product information, stock & categories are accessed via different handlers, to isolate source logic)

As expected, every document handler is integrated as a service. 

Based on the integration **mode**, the service can implement:
- the [DocInstantIntegrationInterface](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Service/Integration/Doc/Mode/DocInstantIntegrationInterface.php)
- the [DocDeltaIntegrationInterface](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Service/Integration/Doc/Mode/DocDeltaIntegrationInterface.php)

> Alternatively, if the delta-full-instant logic is reusable the service can be used for all scopes.

3. [**Document Schema Handler**](https://github.com/boxalino/data-integration-doc-php/blob/master/src/Doc/DocSchemaPropertyHandlerInterface.php)
The document schema handler has the role of managing the property sources:
 * `addPropertyNameDocAttributeMapping(string $propertyName, string $docAttributeName)` helps with mapping between a client setup to the required document schema (ex: [id is mapped to internal_id](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Resources/config/order.xml#L31) )
 * `getAttributeSchema(string $docAttributeName)` and `addSchemaDefinition(string $attributeName, string $schema)` will help create custom property handlers (for ex: declaring [the model for string_attributes or string_localized_attributes](https://github.com/boxalino/data-integration-shopware6/blob/master/src/Resources/config/order.xml#L131) )
 * `getValues():array` is to ensure that every property schema handler will return values for the document handler.

> For ex: the doc_order has a property "contacts" of type Contact, "products" of type Order Product and "voucher" of type Voucher. Each of these can be declared as services of "DocSchemaPropertyHandlerInterface" type.