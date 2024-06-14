## Step 1: Install dependencies

This project requires [Python](https://www.python.org/), [pillow](https://pypi.org/project/pillow/), and [XlsxWriter](https://pypi.org/project/XlsxWriter/) to run.

To install Python: [Python Downloads](https://www.python.org/downloads/)

To install pillow:  
`pip install pillow`  
Detailed installation instructions for Pillow can be found [here](https://pillow.readthedocs.io/en/latest/installation/basic-installation.html).

To install XlsxWriter:  
`pip install XlsxWriter`  
Detailed installation instructions for XlsxWriter can be found [here](https://xlsxwriter.readthedocs.io/getting_started.html).

## Step 2: Clone the repository

You can either clone the repository using Git or download the files from GitHub.

## Step 3: Edit configuration
Before the program can run, a few edits to the config.ini file are required. Running the program without first changing these values will result in errors.

### data_directory
Path to the directory (folder) containing files to be imported.  
Example: `data_directory = C:\Users\SophieGarrett\OnBase Test Data\Files`
```
# Path to the directory (folder) containing files to be imported.
data_directory =
```

### import_file_path
Path to the OnBase data export text file.  
Example: `import_file_path = C:\Users\SophieGarrett\OnBase Test Data\Disk Dump dip import as of 5-31-2024.txt`
```
# Path to the OnBase data export text file.
import_file_path = 
```

### export_directory
Path to the directory (folder) where export CSV and Excel files should be stored.  
Example: `export_directory = C:\Users\SophieGarrett\OnBase Test Data\export`
```
# Path to the directory (folder) where export CSV and Excel files should be stored.
export_directory =
```

### combined_file_directory
Path to the directory (folder) where combined files should be stored.  
Example: `combined_file_directory = C:\Users\SophieGarrett\OnBase Test Data\output_files`
```
# Path to the directory (folder) where combined files should be stored.
combined_file_directory =
```

### Other Settings
All other settings can be left with their default values or customized to your liking.  
For more detailed information about configuration options, see [Configuration](https://github.com/sophiegarrett/OnBase-Data-Exporter/wiki/Configuration).

## Step 4: Run the program!

You can run the program from the command line by first using `cd` to move to the project directory and then using  
`python main.py`.