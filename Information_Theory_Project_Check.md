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
For Web API, see [[Information_Theory_Project_Web_API|Information_Theory_Project_Web_API]] for detail.
For the description of the web frontend and backend by hlwang, see [A-simple-OJ--Online-Judge-system](https://github.com/kongyanye/A-simple-OJ--Online-Judge--system/tree/feima) for detail.
