## Import Options

### data_directory
```
# Path to the directory (folder) containing files to be imported.
data_directory =
```
Example: `data_directory = C:\Users\SophieGarrett\OnBase Test Data\Files`

### import_file_path
```
# Path to the OnBase data export text file.
import_file_path = 
```
Example: `import_file_path = C:\Users\SophieGarrett\OnBase Test Data\Disk Dump dip import as of 5-31-2024.txt`

## Export Options

### export_directory
```
# Path to the directory (folder) where export CSV and Excel files should be stored.
export_directory =
```
Example: `export_directory = C:\Users\SophieGarrett\OnBase Test Data\export`

```
export_csv = True
csv_export_filename = onbase_data.csv
export_excel = True
excel_export_filename = onbase_data.xlsx
```

## Combine Options

### combine_files
```
combine_files = True
```
Determines whether or not to combine files. If this is set to False, files will not be combined. Set to True by default.

### combined_file_directory
```
# Path to the directory (folder) where combined files should be stored.
combined_file_directory =
```
Example: `combined_file_directory = C:\Users\SophieGarrett\OnBase Test Data\output_files`

### combine_skip_existing
```
# Decide whether or not to skip combining/copying files if they already exist in the output directory.
combine_skip_existing = False
```
If this is set to True, files will be skipped if they already exist in the output directory. This is a useful setting to enable if you have a large number of files to combine. If the program is interrupted before it finishes, you can restart it and it will not re-combine the files it has already finished. Set to False by default.