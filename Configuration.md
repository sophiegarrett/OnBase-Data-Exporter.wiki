## Import Options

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

## Export Options

### export_directory
Path to the directory (folder) where export CSV and Excel files should be stored.  
Example: `export_directory = C:\Users\SophieGarrett\OnBase Test Data\export`
```
# Path to the directory (folder) where export CSV and Excel files should be stored.
export_directory =
```

### export_csv
Determines whether or not to export data to a CSV file. The name of the CSV file can be changed. It will be saved to the folder specified by `export_directory`.
```
export_csv = True
csv_export_filename = onbase_data.csv
```

### export_excel
Determines whether or not to export data to an Excel file. The name of the Excel file can be changed. It will be saved to the folder specified by `export_directory`.
```
export_excel = True
excel_export_filename = onbase_data.xlsx
```


## Combine Options

### combine_files
Determines whether or not to combine files. If this is set to False, files will not be combined. Set to True by default.
```
combine_files = True
```

### combined_file_directory
Path to the directory (folder) where combined files should be stored.  
Example: `combined_file_directory = C:\Users\SophieGarrett\OnBase Test Data\output_files`
```
# Path to the directory (folder) where combined files should be stored.
combined_file_directory =
```

### combine_skip_existing
Decide whether or not to skip combining/copying files if they already exist in the output directory.  
If this is set to True, files will be skipped if they already exist in the output directory. This is a useful setting to enable if you have a large number of files to combine. If the program is interrupted before it finishes, you can restart it and it will not re-combine the files it has already finished. Set to False by default.
```
# Decide whether or not to skip combining/copying files if they already exist in the output directory.
combine_skip_existing = False
```