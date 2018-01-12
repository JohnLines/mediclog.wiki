The data is stored in a Comma Separated Values file, the very first line being a header, which is

`Mediclog 1.0,Date time,Systolic,Diastolic,Heart rate,Temperature,Weight,Comment`

Note that the version number following Mediclog is the file format version, rather than the program version.

This is followed by the following fields on each line

1. The record type - at present this is always 1
2. The date and time, in ISO format, which will be in UTC at present. There is a preferences item to switch to local time, but this is not implemented yet  e.g. 2018-01-05 17:09
3. Systolic Blood pressure, an integer
4. Diastolic Blood pressure, an integer
5. Heart rate in beats per second
6. Temperature, in Celsius, to one decimal place, e.g. 36.3
7. Weight, in Kilograms, to one decimal place, e.g. 75.2
8. A comment, optional, but can be used where a note might be relevant.


