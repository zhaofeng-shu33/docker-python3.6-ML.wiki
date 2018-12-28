This project has a front-end interface.
# Python
The principal of the docker is for preventing the untrusted user code reading real machine information.
The version of the `Python` interpreter is 3.6.7.
The preinstalled Python package of `python36ml` is limited:


| Package                   | Version |
|---------------------------|---------|
| absl-py                   | 0.6.1   |
| astor                     | 0.7.1   |
| gast                      | 0.2.0   |
| grpcio                    | 1.17.1  |
| h5py                      | 2.9.0   |
| Keras                     | 2.2.4   |
| Keras-Applications        | 1.0.6   |
| Keras-Preprocessing       | 1.0.5   |
| Markdown                  | 3.0.1   |
| numpy                     | 1.15.4  |
| pandas                    | 0.23.4  |
| Pillow                    | 5.3.0   |
| pip                       | 18.1    |
| protobuf                  | 3.6.1   |
| python-dateutil           | 2.7.5   |
| pytz                      | 2018.7  |
| PyYAML                    | 3.13    |
| scikit-learn              | 0.20.2  |
| scipy                     | 1.2.0   |
| setuptools                | 40.4.3  |
| six                       | 1.12.0  |
| tensorboard               | 1.12.1  |
| tensorflow                | 1.12.0  |
| termcolor                 | 1.1.0   |
| torch                     | 1.0.0   |
| torchvision               | 0.2.1   |
| Werkzeug                  | 0.14.1  |
| wheel                     | 0.32.2  |

If you use any third party packages not listed above, you should install them on the fly.
```Python
import os
os.system('pip install cvxpy')
import cvxpy
```
For Web API, see [Information_Theory_Project_Web_API](../Information_Theory_Project_Web_API) for detail.
# Docker Management
Each team is allocated with a secret access key with 10 characters. 
Each team can be allocated with one and only one sandbox. And the sandbox can not run more than 2 hours. Otherwise, the sandbox will be killed by the server.
Using this secret key, the user can upload the codes, start the sandbox to run the codes, stop the running sandbox or inspect the status of the sandbox.

To be more specific:
* To start running your code, visit [root-url]/manager.php?key=[access_key]&command=start&date=[date]&sn=[sn].
   The date should have the format of 8 numbers, between 20181201 and 20181230. `sn` is shorthand of submission number
   and should be within [0,50].
* check the status of the program by visiting [root-url]/manager.php?key=[access_key]&command=status.
* stop your running program by visiting [root-url]/manager.php?key=[access_key]&command=stop.

# File Management
Since zip files are uploaded by the user. The user has the privilege to view, delete and upload new zip files to the server. 
## Upload 
The upload has some limitations:
1. only zip files are allowed;
2. the nomenclature of uploaded file name is quite strict: [access_key]\_[date]\_[submission_number].zip;
3. you cannot upload the file with exactly the same name.

For uploading, post to `/upload.php` with files with field name "file". To accelerate the testing process, when uploading is successully, the docker is started automatically for the specified access_key.
