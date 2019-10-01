# API Classes

The API wrapper library consists of four main classes for connecting to the Clinical Trials API.

* [`ClinicalTrialsApi`](#clinicaltrialsapi) - Search for trials.
* [`DiseasesApi`](#diseasesapi) - Search for diseases.
* [`InterventionsApi`](#interventionsapi) - Not presently implemented/tested.
* [`TermsApi`](#termsapi) - Search for terms.

[[/images/diagrams/api-classes.png|List of API wrapper classes]]

## ClinicalTrialsApi

Extends `ClinicalTrialsApiInterface`.

**Methods:**

* `getTrialById($id)` - Gets a single trial by trial ID.
* `searchTrialsByGet` - Uses a GET request to retrieve a list of matching trials. **NOT PRESENTLY IMPLEMENTED!!**
* `searchTrialsByPost($searchDoc)` - Searches for a list of trials matching criteria specified in a JSON document.
                        Reference the [API Search Trials by POST documentation](https://clinicaltrialsapi.cancer.gov/#!/Clinical45trials/searchTrialsByPost) for a list of criteria names.
                            The search document takes the form
    ```JSON
    {
        "name1":"value1",
        "name2":"value2"
    }
    ```

## DiseasesApi

Extends `DiseasesApiInterface`.

**Methods:**

* `searchDiseasesByGet` - Uses a GET request to retrieve a list of matching trials. **NOT PRESENTLY IMPLEMENTED!!**
* `searchDiseasesByPost($searchDocument)` - Searches for a list of diseases matching criteria specified in a JSON document. Reference the [API
                            Search Diseases by Get documentation](https://clinicaltrialsapi.cancer.gov/#!/Diseases/searchDiseasesByGet) for a list of criteria names.
                            The search document takes the form
    ```JSON
    {
        "name1":"value1",
        "name2":"value2"
    }
    ```

## InterventionsApi

**NOT PRESENTLY IMPLEMENTED**

Extends `InterventionsApiInterface`.

**Methods:**

* `searchInterventionsByGet` - Uses a GET request to retrieve a list of matching trials. **NOT PRESENTLY IMPLEMENTED!!**
* `searchInterventionsByPost` - Uses a POST request to retrieve a list of matching trials. **NOT PRESENTLY IMPLEMENTED!!**

## TermsApi

Extends `TermsApiInterface`.

**Methods:**

* `getTermByTermKey($term_key)` - Retrieves a specific term by matching its unique `term_key` identifier.
* `searchTermsByGet()` - Uses a GET request to retrieve a list of matching trials. **NOT PRESENTLY IMPLEMENTED!!**
* `searchTermsByPost($searchDocument)` - Searches for a list of terms matching criteria specified in a JSON document.
        Reference the [API searchTermsByGet documentation](https://clinicaltrialsapi.cancer.gov/#!/Terms/searchTermsByGet) for a list
        of criteria names. The search document takes the form
    ```JSON
    {
        "name1":"value1",
        "name2":"value2"
    }
    ```
