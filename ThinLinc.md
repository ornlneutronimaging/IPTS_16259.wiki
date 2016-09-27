##Method 2 - using ThinLinc##

Connect to CG1D-analysis2 computer using ThinLinc client or browser (https://cg1d-analysis2.ornl.gov)

![ThinLinc Log In](https://github.com/JeanBilheux/IPTS_screenshots/blob/master/ThinLinc/login_window)

 **1.** Start a terminal

![Terminal](https://github.com/JeanBilheux/IPTS_screenshots/blob/master/ThinLinc/terminal)

If you already worked on your notebook for this proposal, go directly to step **3.**

 **2.** First time you connect, you need to copy the right notebook to your account. To do so, from the terminal window, launch the following script
```
> /SNS/users/j35/notebooks/setup_ipts_16259
```

 **3.** Move to the IPTS notebook folder
```
> cd ~/notebooks/IPTS_16259
```

 **4.** Start the jupyter notebook
```
> /HFIR/CG1DImaging/shared/start-jupyter
```

![Notebook entry point](https://github.com/JeanBilheux/IPTS_screenshots/blob/master/ThinLinc/notebook_top.png)

 **5.** Then check the current python environment in the top right part of the window. If this one displayed anything else than **imaging**, you need to perform the next step. Otherwise, you are done!

![current kernel](https://github.com/JeanBilheux/IPTS_screenshots/blob/master/ThinLinc/current_kernel_displayed.png)

 **6.** Select the right python environment

![imaging kernel](https://github.com/JeanBilheux/IPTS_screenshots/blob/master/ThinLinc/kernel_choice.png)