### Common use cases
#### Useful images

* ubuntu:14.04: less than 200MB, which makes it a good place to start.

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

### References

[Dockerfile references](https://docs.docker.com/engine/reference/builder/).

[Installing TensorFlow](https://www.tensorflow.org/versions/r0.9/get_started/os_setup.html#pip-installation).