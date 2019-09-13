# Creating a model class.

Before starting, you'll need to find out what data the model should contain. Since this doesn't appear in the
swagger document, there are two approaches you can take:

* Invoke the method from the [Human-readable documentation](https://clinicaltrialsapi.cancer.gov/) to find the
  list of JSON attributes and observe the data types.
* Review the C# classes used in the [WCMS API](https://github.com/NCIOCPL/wcms-cde/tree/master/CDESites/CancerGov/SiteSpecific/Modules/CancerGov.ClinicalTrialsAPI) (This is likely the quicker option.)

For each property of the JSON structure, you will need

* The property's name for use in PHP.
* The property's JSON name (in some cases, this may be the same name).
* The property's type.

So for a document such as this:
```JSON
{
	"term_key": "acute_myeloid_leukemia_in_remission",
	"term": "Acute Myeloid Leukemia in Remission",
	"codes": ["C3588"]
}
```

These properties would exist

PHP Name | JSON name | type
--- | --- | ---
TermKey | term_key | string
Term | term | string
Codes | codes | string[]

To create the new model class:

1. In `{workspace}lib/Client/Model/`, copy `Skeleton.php` to the a new file matching the class name (e.g. To implement the
   `Disease` model, copy `Skeleton.php` to `Disease.php`.)
2. Update the following places in the new class file. (See comments in Skeleton.php for details.)
    * class name
    * `swaggerModelName` variable
    * `swaggerTypes` array.
    * `swaggerFormats` array.
    * `attributeMap` array.
    * `setters` array.
    * `getters` array.
    * `__construct` method (constructor).
    * `listInvalidProperties` method.
