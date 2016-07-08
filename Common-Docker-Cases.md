### Common use cases
#### Installing packages
It is straightforward to install other packages via the Dockerfile
   ```
   RUN pip install --upgrade numpy
   ```
One common use case is that dependencies are specified in a pip requirements file `requirements.txt`, which we can add to docker with the command `ADD <src>... <dest>`
   ```
   ADD ./requirements.txt /user/requirements.txt
   RUN pip install -r /user/requirements.txt
   ```
More references on Docker files can be found [here](https://docs.docker.com/engine/reference/builder/).

Instructions for installing TensorFlow via pip can be found [here](https://www.tensorflow.org/versions/r0.9/get_started/os_setup.html#pip-installation).