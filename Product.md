The Product resource lets you update and create products in a merchant's store. You can use product variants with the Product resource to create or update different versions of the same product.

# JSON - The Product resource

**Properties**

`handle - string`

A unique human-friendly string for the product. Automatically generated from the product's title. Used by the Liquid templating language to refer to objects.

---

`id - uint`

An unsigned 64-bit integer that's used as a unique identifier for the product. Each id is unique across the Openfy system. No two products will have the same id, even if they're from different shops.

---

# GET - Retrieve a single product

Retrieve a single product.
