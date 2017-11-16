## Description

CloseIT SAS reader is a PDI step plugin intended for reading data from SAS files (sas7bdat). It is based on the [Parso library](https://github.com/epam/parso) .

## Features
* <b>support compressed SAS files</b>
* <b>column order independence</b> - plugin use inserted SAS column names to identify fields in input rows, so any column order change on input won't have impact on your transformation
* <b>column renaming</b> - you can rename original SAS column names just in one step, so you do not have to use other step for this
* <b>output data type change</b> - the step can convert SAS datatypes to desired output format in best possible way
* <b>intensive step checks</b> - PDI transformation verification function will execute several step checks, you will be informed about possible problems and about defined SAS file.
