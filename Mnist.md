Mnist instruction:

Each `access_key` owns a directory and the user can upload the Python codes to this directory.
The server uses sandbox to run your Python codes. This is a kind of virtual environment.
1. For the first time, visit [root-url]/mnist/manager.php?key=[access_key].
1. You can visit [root-url]/mnist/[access_key]/upload.php to upload your files.
1. To run your code, visit [root-url]/mnist/manager.php?key=[access_key]&command=start.

After your code is running, you can do the following things:

* check the status of the program by visiting [root-url]/mnist/manager.php?key=[access_key]&command=status.
* stop your running program by visiting [root-url]/mnist/manager.php?key=[access_key]&command=stop.
* check the output results of the program by visiting [root-url]/mnist/[access_key]/upload.php. You can find `result.txt`.


