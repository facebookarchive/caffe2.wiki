A container is created for every commit to Caffe2, for a variety of configurations. You can find the full list [here](https://ci.pytorch.org/jenkins/job/caffe2-master/). You can use these containers directly, for example to test your code with a new Caffe2 feature, or to debug an issue.

For the following build environments, we build and push a container to DockerHub for every commit to master:
* py2-gcc5-ubuntu16.04 (tagged `snapshot-py2-gcc5-ubuntu16.04`)
* py2-cuda8.0-cudnn7-ubuntu16.04 (tagged `snapshot-py2-cuda8.0-cudnn7-ubuntu16.04`)
* py2-cuda9.0-cudnn7-ubuntu16.04 (tagged `snapshot-py2-cuda9.0-cudnn7-ubuntu16.04`)

# FAQ

* **Q: How can I run GDB inside a container?**

  **A:** Add `--cap-add sys_ptrace` to your `docker run` command to enable the `SYS_PTRACE` capability.

* **Q: How do I figure out the container's IP address?**

  **A:** For example:

     ```
     $ apt-get update
     $ apt-get install -y iproute2
     $ ip addr show
     ```

* **Q: How do I run Jupyter?**

  **A:** Enable port forwarding by adding `--port 8080` (for example) to your `docker run` command.
     
     Figure out the IP address of the container (see above). Then run:

     ```
     $ pip install jupyter
     $ jupyter notebook --ip=172.17.0.2 --port 8080 --allow-root
     ```