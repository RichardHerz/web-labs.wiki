The file process_plotter_info.js is specific to one lab. It defines JS object plotInfo, which contains definitions of the plots which are to appear on the web page. These definitions are read and processed by the methods of JS object plotter which is defined in file process_plotter_flot.js or other common process_plotter files. 

JS object plotInfo contains one method, initialize. This method is called by method controller.openThisLab. It defines one child object of plotInfo for each plot. Each child object defines one plot. 

Method controller.updateDisplay uses the length of object plotInfo after subtracting one for method initialize, in order to plot all the plots. 

Each variable listed in plotInfo has a varShow option. A value of 'show' displays the variable on the plot and in the plot legend. A value of 'tabled' does not show the variable on the plot nor in the legend. A value of 'hide' or other value shows the variable in the legend but not on the plot. All variables listed in plotInfo show in the popup table produced by the Copy Data buttons, which call the interfacer.copyData() method in file process_interfacer.js. Variables not listed in plotInfo will not appear in the plot, legend nor table. 

The legend for a plot can be shown or hidden by setting the plotLegendShow option of the variable to true (1) or false (0).  
