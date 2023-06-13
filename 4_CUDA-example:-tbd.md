[CUDA example on TX2](https://developer.nvidia.com/blog/cuda-jetson-nvidia-nsight-eclipse-edition/)

1. File->New->CUDA C/C++ Project
2. Import an existing CUDA sample to start the Project Creation wizard
3. The Example application relies on data files that reside in the data/ subfolder of the application, which you will need to copy to the target system.


int main(int argc, char **argv)
{
    printf("NOTE: The CUDA Samples are not meant for performance measurements. Results may vary when GPU Boost is enabled.\n\n");

#if defined(__linux__)
    setenv ("DISPLAY", ":0", 0);
#endif
***
