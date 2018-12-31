The file process_plotter_info.js is specific to one lab. It defines JS object plotInfo, which contains definitions of the plots which are to appear on the web page. These definitions are read and processed by the methods of JS object plotter which is defined in file process_plotter_flot.js or other common process_plotter files. 

JS object plotInfo contains one method, initialize. This method is called by method controller.openThisLab. It defines one child object of plotInfo for each plot. Each child object defines one plot. 

Method controller.updateDisplay uses the length of object plotInfo after subtracting one for method initialize, in order to plot all the plots. 

