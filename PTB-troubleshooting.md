# Psychtoolbox (PTB) troubleshooting
## Case: Freezing while using Fullscreen window
Solutions:

1. Use Alt+TAB to switch to another program
2. In MATLAB/octave you can use the function `commandwindow` to switch to the command window. Thus, type `commandwindow` at the end of your code. Then, while the program is running type `sca` and hit enter. This command stops alls PTB processes.
