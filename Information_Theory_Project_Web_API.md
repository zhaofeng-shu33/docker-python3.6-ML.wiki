# Docker Management
Each team is allocated with a secret access key with 10 characters. 
Each team can be allocated with one and only one sandbox. And the sandbox can not run more than 2 hours. Otherwise, the sandbox will be killed by the server.
Using this secret key, the user can upload the codes, start the sandbox to run the codes, stop the running sandbox or inspect the status of the sandbox.

To be more specific:
* To start running your code, visit `[root-url]/manager.php?key=[access_key]&command=start&date=[date]&sn=[sn]`.
   The date should have the format of 8 numbers, between 20181201 and 20181230. `sn` is shorthand of submission number
   and should be within [0,50].
* check the status of the program by visiting `[root-url]/manager.php?key=[access_key]&command=status`.
* stop your running program by visiting `[root-url]/manager.php?key=[access_key]&command=stop`.

# File Management
Since zip files are uploaded by the user. The user has the privilege to view, delete and upload new zip files to the server. Also, the user can access the log files, which is the print output of docker Python.
## Upload 
The upload has some limitations:
1. only zip files are allowed;
2. the nomenclature of uploaded file name is quite strict: [access_key]\_[date]\_[submission_number].zip;
3. you cannot upload the file with exactly the same name.

For uploading, **Post** to `/upload.php` with files with field name "file". To accelerate the testing process, when uploading is successully, the docker is started automatically for the specified access_key.

## View
**Get** method to `/manager.php` with query string `command=view&&key=[access_key]`(required) and `date=[date]`(optional, if not provided, all dates are listed).
The returned results are json string, not html page.  It is an array with each element consisting of zip file name, its size and its submitted time.

## Delete
**Get** method to `/manager.php` with query string `command=delete&key=[access_key]&date=[date]&sn=[sn]`. The parameters meaning can be found from above.

## Download
Normally, the user can not visit the zip files directly by visiting the url. But the file can be downloaded by using the Web API. **Get** method to `/manager.php` with query string `command=download&key=[access_key]&date=[date]&sn=[sn]`.

## Log
The user can access the log directly by visiting `/log/[log_file_name]`. The nomenclature of the log file name is 
[access_key]\_[date]\_[submission_number].txt.