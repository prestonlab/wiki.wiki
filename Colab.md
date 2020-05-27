Colab runs Jupyter Notebooks in the cloud, allowing people to share and collaborate using notebooks. See the [introduction](https://colab.research.google.com/notebooks/intro.ipynb) notebook for an overview. There are also instructive notebooks, such as one on using [Pandas](https://colab.research.google.com/notebooks/mlcc/intro_to_pandas.ipynb).

## Creating and sharing a notebook

Colab notebooks are stored in Google Drive and are shared like a regular file on the platform. In order to allow for multiple people to edit and access the notebook, first, create a shared directory that gives editing access to everyone. 

## Mounting Google Drive

If the data you would like to use is in Google Drive, files can be accessed through mounting Google Drive locally. When the following code is executed, you will be redirected to a page where you can log in and receive a verification code. Copy and paste the code into the box provided. 
```python

from google.colab import drive
drive.mount(‘/content/gdrive’)

```
To save out files created such as RDMs, np.savetxt can be used. Example of this being used can be found [here](https://colab.research.google.com/drive/1qHryaHvijEoCis2swEN5wNj9cXAVrh7m?usp=sharing). 
```python
[Name] = '/content/gdrive/My Drive/mturk Colab/rdms/[Name].txt'
np.savetxt([Name], [rdm Name])
```

## Making data available in a notebook

Upload your spreadsheet into your Google Drive. First, the library is imported, then the user is authenticates using Google credentials. Once the following code is executed, a link along with a login box will appear. Click on the link and follow the instructions to copy the verification code given into the login box. 
```python

from google.colab import auth
auth.authenticate_user()

import gspread
from oauth2client.client import GoogleCredentials

from IPython.display import display
gc = gspread.authorize(GoogleCredentials.get_application_default())
worksheet = gc.open('[Worksheet Name]').sheet1
```

Further documentation can be seen [here](https://colab.research.google.com/notebooks/snippets/sheets.ipynb). 

## Installing new packages
A majority of the commonly used packages are installed. All major Python libraries are included including Matplotlib and many others. Bash commands are also supported. 
New packages can be installed using the following command:
```python

!pip install [package name] 

```

## Limitations

Due to the Google Colab providing resources for free, characteristics such as GPU types available, maximum VM lifetime, idle timeout periods, and other factors vary over time. In addition, users who use Colab for long-running computations may run into more issues surrounding usage limits and access to GPUs as compared to those that use Colab interactively. 
Colab Pro is a paid tier option that offers faster GPUs, longer runtimes, and more memory. 

