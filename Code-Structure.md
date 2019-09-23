# Code Structure

Code for the `nciocpl/clinical-trial-search` library was initially created via a code generator.

The [NCI Clinical Trial Search API](https://clinicaltrialsapi.cancer.gov/) is documented via a
swagger document. Unfortunately, the document omits the metadata describing the objects
returned from the various API functions.

The [Swagger Codegen tool](https://swagger.io/tools/swagger-codegen/) was utilized to 
generate an initial version of the code, however the resulting code methods required models to be
created by hand in addition to modifying the API classes to return objects.

## Namespace

The library uses [PSR-4 compliant namespaces](https://www.php-fig.org/psr/psr-4/).

* `NCIOCPL\ClinicalTrialSearch` is mapped to the base `lib` directory.
* `TEST` (unit tests) is mapped to the `test` directory.

## Directories

* `lib` Contains the API classes and their interfaces.
* `lib\Model` Put all models in here.
* `SwaggerGenerated` Code files created by the Swagger Codegen tool which have not been modified
                    (and should not be).
* `test` Unit tests

## Classes

**API**

All API classes are in the root `NCIOCPL\ClinicalTrialSearch` namespace and implement
a corresponding Interface class.  (e.g. `TermsApi` implements `TermsApiInterface`.)

The API classes also contain code for asynchronous calls. This code was generated
by the Swagger Codegen tool and has not been updated to return data objects.

[[/images/diagrams/model-common-class.png|API classes]]

