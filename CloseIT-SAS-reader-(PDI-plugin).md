## Description

CloseIT SAS reader is a PDI step plugin intended for reading data from SAS files (sas7bdat). It is based on the [Parso library](https://github.com/epam/parso). Plugin was tested with **PDI 7.0**.

#### Support compressed SAS files

Plugin supports reading from both compressed and uncompressed SAS files. You do not need to set anything, just choose your .sas7bdat file.

#### Column renaming

Plugin reads column names from SAS file. The output column names are copied by default, but you can easily set new names in this step, so there is no need for any additional PDI step to do this job.

#### Column order independence

You can specify your own order of output columns that is independent on the original order inside the SAS file. So, for plugin is no problem if the format of SAS file is changing. Your PDI transformation can stay untouched.

#### Output data type change

Plugin will suggest you an appropriate kettle data type to transform source SAS data into. If you select __Prefer BigNumber over Number__ , than the fields with possible kettle __Number__ data type are replaced with __BigNumber__ field.

## Usage

### Installation

First, you will need to install the plugin to PDI. To do this, you can use Pentaho [Marketplace](http://www.pentaho.com/marketplace/). 
Marketplace should be available from your PDI Spoon. 

Go to _Tools/Marketplace_ and the Marketplace should start.

## License

CloseIT SAS reader is free software: You can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; version 3 of the License.

This program is distributed WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should receive a copy of the GNU General Public License along with this program. If you did not, please see http://www.gnu.org/licenses/.