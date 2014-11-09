# Installation notes
Until now, this project was only used on Unix platform. Any help to make this profiler work with other architectures is welcomed.

# Unix

**Note that you will need administrator privileges to complete the installation.**

 - Download the project
	 - As a zip archive: [`wget https://github.com/LTPV/LTPV/archive/master.zip`](https://github.com/LTPV/LTPV/archive/master.zip)
	 - With git: `git clone https://code.google.com/p/ltpv/`
 - Open a terminal in ltpv/: `cd ltpv/`
 - Run the auto-installation script: `chmod +x ./autoinstall && sudo ./autoinstall`
 - This is it! You can try the profiler with the provided OpenCL example: `cd Examples/OpenCL_example && ltpv "./main"`
