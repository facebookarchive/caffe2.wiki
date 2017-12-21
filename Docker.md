A container is created for every commit to Caffe2, for a variety of configurations. You can find the full list [here](https://ci.pytorch.org/jenkins/job/caffe2-master/). You can use these containers directly, for example to test your code with a new Caffe2 feature, or to debug an issue.

# FAQ

* Q: How can I run GDB inside a container?

  A: Add `--cap-add sys_ptrace` to your `docker run` command to enable the `SYS_PTRACE` capability.
