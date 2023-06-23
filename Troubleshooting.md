## ReciPro installation is complete but doesn't start at all (the "Now Loading..." window does not appear). 
Install (or re-install) .Net Desktop Runtime 7.0. 


## The "Now Loading..." window appears, but it stops in the middle of the process.
In this case, there are the following possible causes.
### Issue with loading the registry
Try to clear all registries in "\HKEY_CURRENT_USER\Software\Crystallography\ReciPro"
### Issue with OpenGL compatibility
Try to launch ReciPro with the CTRL key held down. By this operation, ReciPro will be launched with OpenGL disabled.
### Issue with loading the initial crystal list
