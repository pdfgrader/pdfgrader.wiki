# Linux

1. Clone the repository `git clone https://github.com/pdfgrader/pdfgrader` 
2. From the `program` directory, run the installDependencies script with `./installDependencies.sh`. If it doesn't work, please refer to the frequently asked questions. This will install all the necessary dependencies.
3. `pdfgrader/program/maintain.sh` is a script meant to build pdfgrader with make, then create a tar distribution. Run it as well. 
4. From here, you should be able to see the tar distribution, as well as a runnable pdfgrader program. Run `./pdfgrader` to start. 

# Windows

 Currently, there is no option to download as an .exe - ideally, users would be running a terminal with a Linux subsystem and utilize a separate display server as mentioned above. 

The steps for installation and operation are the same as Linux for the most part. Users and developers alike on a windows system will most likely need a separate display server to communicate with whatever subsystem they’re using in order to open windowed applications from the command line however. We recommend Xming, but there are a variety of other options for this.

# Frequently Asked Questions

### Scripts won't run? 
You most likely need to just go in and `chmod +x ./installDependencies.sh` it and let it run. Earlier generations of PDFGrader developers told us it was just about impossible to do any meaningful development on school computers also. 

### Scripts run, but getting errors
This never happened to us during testing, but there is a list of programs used in the make/installation process. Check the sidebar. 

### Is there Mac support? 
Somehow, none of the developers have access to MacOS machines. Hopefully it works - you're welcome to try and report back to us if anything breaks. 