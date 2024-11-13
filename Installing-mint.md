## Status quo

Currently, mint is more of a pet-project than anything official, so it isn't available from any package managers.
It must be downloaded from the [github repo](https://github.com/Eric-McKinney/mint) and be built from source.
The following steps are for linux systems. If you are using windows or mac, the numbered steps should be the same,
but the way the steps are followed will likely be different.

## Prerequisites

- make
- gcc
- readline
- git or unzip (or some other way to extract zip files)

## Steps (without git)

1. From the [github repo](https://github.com/Eric-McKinney/mint), click the "code" button.

![image](https://github.com/user-attachments/assets/03d9162f-bfc3-4192-81c7-33d98087161a)

2. Click the "download zip" button in the dropdown menu

![image](https://github.com/user-attachments/assets/b8671f6a-c9b9-4a81-9761-c87c9a12dd0b)

3. Once downloaded, unzip the files

`unzip mint-main.zip` \
`cd mint-main`

4. Compile mint using the makefile

`make`

5. Make sure mint is working by running a few commands in the cli or by running the test suite with `make runtests`

`./bin/mint` \
Try doing a few math operations \
When you are done, end the cli with `exit` or `quit`

6. (optional) If mint is working, move it into some directory in your PATH (e.g. /usr/local/bin)

`mv ./bin/mint /usr/local/bin`

7. (optional) Remove the source files and zip file

If you haven't already, move the mint executable out of the way before removing anything \
`cd ..` \
`rm -rf mint-main.zip mint-main` \
Alternatively, you can remove just the object files and compiled tests (if you ran the test suite) with `make clean`

## Steps (with git)

1. In the directory you want to install mint in, run `git clone https://github.com/eric-mckinney/mint.git`
2. Run `cd mint && make` to compile mint
3. Verify mint is working by either running `./bin/mint` and trying some arithmetic or by running the test suite with `make runtests`
4. (optional) If mint is working, move it into some directory in your PATH (e.g. /usr/local/bin)
5. (optional) After moving the mint executable out of ./bin, remove the object files and compiled tests with `make clean`
6. (optional) Remove the source files with `cd .. && rm -rf ./mint`
