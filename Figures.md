# Resources for making figures
This wiki page will have posted examples of code for different figures along with general tips for lab figures.

### Seaborn
Seaborn is a python package that is built on top of the matplotlib package. If you don't have either package installed in your python environment you can use the command `pip install seaborn matplotlib`  
The easiest way to use seaborn is with pandas!  
If you import a csv using `fig_df = pd.read_csv('data_file.csv')` you can call individual column names in seaborn  
![Example jointplot figure ](https://github.com/prestonlab/wiki/blob/master/figures/fig_2d_hip_hist.png)   
Code used to generate figure `sns.jointplot('PHC Post Class Acc','HIP RS Intx',data=fig_df,kind='reg',ci=95)`  
