## Description

CloseIT SAS reader is a PDI step plugin intended for reading data from SAS files (sas7bdat). It is based on the [Parso library](https://github.com/epam/parso) .

#### support compressed SAS files

Plugin supports reading from both compressed and uncompressed SAS files. You do not need to set anything, just choose your .sas7bdat file.

#### column renaming

Plugin reads column names from SAS file. The output column names are copied by default, but you can easily set new names in this step, so there is no need for any additional PDI step to do this job.

#### column order independence

You can specify your own order of output columns that is independent on the original order inside the SAS file. So, for plugin is no problem if the format of SAS file is changing. Your PDI transformation can stay untouched.

#### output data type change

Plugin will suggest you an appropriate kettle data type to transform source SAS data into. 


