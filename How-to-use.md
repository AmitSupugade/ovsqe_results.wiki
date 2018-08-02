# About
* The purpose of this wiki page is to help you write a python script to upload your test results to google sheets.

* You will need to write script similar to [OffloadResults.py](https://github.com/AmitSupugade/ovsqe_results/blob/master/OffloadResult.py). Feel free to refer to this script while writing your own script.

* I have tried to explain everything in detail. If you already know the information, kindly ignore it. If you have any questions or need any help, feel free to reach out to me.



# Before you begin:
* In order to begin using this api to upload results to google sheet, you need:
  * 'Result template file' - All new result sheets will be a copy of this template. Ex: [OVS Offload Template](https://docs.google.com/spreadsheets/d/1CcYBMjEul1GyrTSYvUvCAuqBoi7Dd66Lqk1_PltrnHA)
  * 'Result folder' - All result files will be created in this folder.

* You will need basic understanding of Python to be able to use this api. [Tutorial](https://www.tutorialspoint.com/python/index.htm)



# Steps to write python script that will upload results:
* Your script to upload results to Google sheets should do following tasks:
  1. Import libraries, Structuring the script and processing input
  2. Initialise various parameters
  3. Create a new result sheet from your result template.
  4. Find sheets and cells in spreadsheet to upload various result parameters.
  5. Upload results to sheet.


## 1. Importing libraries and structuring script
* You can simply copy and paste below code at the beginning of your script.
```
from __future__ import print_function
from apiclient.discovery import build
from httplib2 import Http
from oauth2client import file, client, tools
from oauth2client.file import Storage
import argparse
import json
import os
import sys
from GoogleSheet import GoogleSheet
from GoogleDrive import GoogleDrive
```

* Define a class and initialize it to accept and assign all input parameters to various variables.
```
class OffloadResult(object):
    def __init__(self, args):
        self.result = args.result[0]
        ...
```

* Define main, Initialize argument parser and specify switches for all the input parameters that your script can accept.
```
if __name__ == "__main__":
    parser = argparse.ArgumentParser(description='OVS OFFLOAD Results to Google sheets')
    parser.add_argument('--result', nargs=1, type=str, help='Name of the result sheet', required=True)
    ...
```

* Create object of a class you defined
```
args = parser.parse_args()
offload_result_sheet = OffloadResult(args)
```


## 2. Initialise various parameters
* You should process all input data and structure it so your script can access it easily as and when required.
  * Example: 
    * In OffloadResult.py, --data is a list(Array in bash) of result values for multiple tests. 
    * I stored this list in variable 'data_list'. 
    * I divided this long list into smaller list so that each smaller list has result values of a single test.
    * You need to process your input data so that it will be easier to access and use it as required. 
```
self.data_list = [args.data[10 * i:10 * (i + 1)] for i in range(int(len(args.data) / 10))]
```

* You must define three variables:
  * template: It is the ID of a template sheet.
  * titles: It is a list of titles of all the sheets in the template.
  * folder: It is a ID of a result folder.


## 3. Create result sheet
* You need to initialise the GoogleSheet object. It needs template_id, list of titles, Name of result sheet and folder_id as parameters.
```
self.gsheet = GoogleSheet(self.template, self.titles, self.result, self.folder)
```

* Get testcell: You need to write a function that will return a testcell in format 'sheet!cell'. Our script will check if this cell is empty, if not, it will create a new sheet by adding '_num' to name of result sheet and update results in that sheet.
```
testcell = self.get_test_cell(self.driver, self.topo)
```

* To create a result sheet you need to call 'get_resultsheet' function of GoogleSheet object. The function takes two parameters 'testcell' and 'Name of result sheet'. 
```
self.resultsheetId = self.gsheet.get_resultsheet(testcell, self.result)
```


## 4. Find sheet and cells
* Before you could upload result values to result sheet, you need to identify the cells to upload the result values. 

* You need to write various functions to identify cells for all the values. Functions should return cells in the format 'sheet!cell'.

* You could write functions similar to 'get_latency_cell',  'get_throughput_cell' and 'get_resultsheet_titles' in 'OffloadResult.py'.


## 5. Upload results
* GoogleSheet object has two functions that uploads data row-wise or column-wise.
  * Row-wise will upload in below sequence- A1, B1, C1, A2, B2, C2.
  * Column-wise will upload in below sequence- A1, A2, B1, B2, C1, C2.
  * Data can be uploaded to single cell using any of the above functions.

* You could write functions similar to 'update_throughput', 'update_latency' to upload data from list.

* You could write function similar to 'update_ovs_version' to upload data to single cell.

* In order to upload all results, You could write a function similar to 'update_offload_resultsheet' that will use functions defined earlier and update all results to resultsheet.