### Common use cases
#### Installing packages

It is straightforward to use package managers by running commands in the Dockerfile
   ```
   RUN pip install --upgrade numpy
   ```
One common use case is that dependencies are specified in a pip requirements file `requirements.txt`, which we can add to docker with the command `ADD <src>... <dest>`
   ```
   ADD ./requirements.txt /user/requirements.txt
   RUN pip install -r /user/requirements.txt
   ```

### References

[Dockerfile references](https://docs.docker.com/engine/reference/builder/).

[Installing TensorFlow](https://www.tensorflow.org/versions/r0.9/get_started/os_setup.html#pip-installation).

#### Useful images

* ubuntu:14.04: less than 200MB, which makes it a good place to start
* [codalab/ubuntu:1.9](https://hub.docker.com/r/codalab/ubuntu/): Java 1.8, Python 2.7, Anaconda 2.1 etc. are installed. But it is around 5GB
* [tensorflow](https://hub.docker.com/r/tensorflow/tensorflow/): official tensorflow image