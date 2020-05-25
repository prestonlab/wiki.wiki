Colab runs Jupyter Notebooks in the cloud, allowing people to share and collaborate using notebooks. See the [introduction](https://colab.research.google.com/notebooks/intro.ipynb) notebook for an overview. There are also instructive notebooks, such as one on using [Pandas](https://colab.research.google.com/notebooks/mlcc/intro_to_pandas.ipynb).

## Creating and sharing a notebook

Colab notebooks are stored in Google Drive and are shared like a regular file on the platform. In order to allow for multiple people to edit and access the notebook, first, create a shared directory that gives editing access to everyone. 

## Making data available in a notebook

Upload your spreadsheet into your Google Drive.

`from google.colab import auth`
`auth.authenticate_user()`

`import gspread`
`from oauth2client.client import GoogleCredentials`

`from IPython.display import display`

`gc = gspread.authorize(GoogleCredentials.get_application_default())`

`worksheet = gc.open('[worksheet name]').sheet1`


## Installing new packages
A majority of the commonly used packages are installed. All major Python libraries are included including Matplotlib and many others. Bash commands are also supported. 
New packages can be installed using the following command:
`!pip install [package name]` 
## Limitations

Due to the Google Colab providing resources for free, characteristics such as GPU types available, maximum VM lifetime, idle timeout periods, and other factors vary over time. In addition, users who use Colab for long-running computations may run into more issues surrounding usage limits and access to GPUs as compared to those that use Colab interactively. 
Colab Pro is a paid tier option that offers faster GPUs, longer runtimes, and more memory. 

