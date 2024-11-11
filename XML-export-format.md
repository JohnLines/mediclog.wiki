Ideally there would be a standard XML format for exchanging Medical data, and Mediclog would export using that.

The format items would be something like (but in XML)

* person-ID - specific to the receiving system, e.g. NHS number
* MeasurementStandard - which measurement system is used, e.g. [LOINC](https://en.wikipedia.org/wiki/LOINC)
* * date
* * * Measurement1 and value - e.g. [8480-6](https://loinc.org/8480-6) and a Systolic Blood pressure value.
* * * Meausrement2 and value
* * * ...
* * date
* * * more measurements

