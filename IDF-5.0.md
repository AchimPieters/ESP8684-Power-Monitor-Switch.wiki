# INSTALLING IDF 5.X

## IDF Docker Image

IDF Docker image (espressif/idf) is intended for building applications and libraries with specific versions of ESP-IDF, when doing automated builds.

The image contains:

Common utilities such as git, wget, curl, zip.
Python 3.7 or newer.
A copy of a specific version of ESP-IDF (see below for information about versions). IDF_PATH environment variable is set, and points to ESP-IDF location in the container.
All the build tools required for the specific version of ESP-IDF: CMake, ninja, cross-compiler toolchains, etc.
All Python packages required by ESP-IDF are installed in a virtual environment.
The image entry point sets up PATH environment variable to point to the correct version of tools, and activates the Python virtual environment. As a result, the environment is ready to use the ESP-IDF build system.

The image can also be used as a base for custom images, if additional utilities are required.

## Setting up Docker

Before using the espressif/idf Docker image locally, make sure you have Docker installed. Follow the instructions at https://docs.docker.com/install/, if it is not installed yet.

If using the image in CI environment, consult the documentation of your CI service on how to specify the image used for the build process.

## ESP-IDF Docker Image

This is a Docker image for the [Espressif IoT Development Framework (ESP-IDF)](https://github.com/espressif/esp-idf). It is intended for building applications and libraries with specific versions of ESP-IDF, when doing automated builds.

This image contains a copy of ESP-IDF and all the tools necessary to build ESP-IDF projects.

Go to https://hub.docker.com/r/espressif/idf for the latest release. These releases can be found under TAGS.

Select release 5.x and up.

Then Open a Teminal box on your mac and type `docker pull espressif/idf:release-v5.x` where x is your version number.

