In order to use trigger in MATLAB a compiler is necessary
You can check your compiler using the command "mex setup" in MATLAB.

If you cannot select a compiler in MATLAB you do not have installed a compiler on your system.
It might also be that your installed compiler is not recognized. 
One possibility is to use the Windows SDK.
Due to a bug specific steps have to be executed:

1. Uninstall the Microsoft Visual C++ 2010 x64/x86 Redistributable
1. Install the [[Windows SDK 7.1|http://www.microsoft.com/en-us/download/details.aspx?id=8279]]
   1. uncheck 'Visual C++ Compilers'
   1. uncheck 'Microsoft Visual C++ 2010'
1. Apply the [[patch for Windows SDK 7.1|http://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=4422]]
1. Install the Microsoft Visual C++ 2010 Redistributable
   1. [[x64|http://www.microsoft.com/en-us/download/details.aspx?id=14632]]
   1. [[x86|http://www.microsoft.com/en-us/download/details.aspx?id=5555]]
1. Go back to MATLAB and use "mex-setup" and select the compiler

