# Models

All models are in the `NCIOCPL\ClinicalTrialSearch\Model` namespace.
Each model implements the generated
`NCIOCPL\ClinicalTrialSearch\SwaggerGenerated\Model\ModelInterface` interface.
Models also extend the `ModelCommon` class which provides support for getter/setter methods
and properties and the methods required for the `ArrayAccess`.

## Implementing Models

Because the original [Clinical Trials API swagger document](https://clinicaltrialsapi.cancer.gov/json/clinical-trials-search-api.json)
does not include model metadata, models must be implemented manually. The general steps are
to copy the `Skeleton.php` file (in `lib/Model`) and update metadata variables to set the
values used by the deserializer.

See the [model creation instructions](Create-a-model-class) instructions for further details.

## Magic Methods and Properties

To reduce the amount of boilerplate code in model classes the PHP
"[Magic Methods](https://www.php.net/manual/en/language.oop5.magic.php)"
[`__call()`](https://www.php.net/manual/en/language.oop5.overloading.php#object.call),
[`__get()`](https://www.php.net/manual/en/language.oop5.overloading.php#object.get), and
[`__set()`](https://www.php.net/manual/en/language.oop5.overloading.php#object.set)
are implemented in `ModelCommon`. The getters and setters (e.g. `Term::getTermType()` and `Term::setTermType()`)
are implemented via `ModelCommon::__call()` and properties (e.g. `ClinicalTrial::NCTIC`) are implemented via
`ModelCommon::__get()` for retrieving the value and `ModelCommon::__set()` for setting it.

The result is that model implementations have few instance methods and are mostly just made up of
the static metadata required by the serializer. Instance data is stored in a "property bag", keyed
off the property name.

[[/images/diagrams/model-common-class.png|Sample model class]]

## Top-Level Models

Each of the top-level models also has a matching Collection model which is returned by API `search` methods.

* [`ClinicalTrial`](Clinicaltrial-Model) - Represents a single clinical trial
* [`Disease`](Disease-Model) - Represents a single disease or cancer type
* `Intervention` **NOT PRESENTLY IMPLEMENTED**
* [`Term`](Term-Model) - Represents a single term.