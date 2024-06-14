## Dependency Versions

This project was developed using Python 3.12, XlsxWriter v3.2.0, and pillow v10.3.0. If you are having issues, it might be helpful to try reverting to those versions.  


## File Extensions

In the course of developing this project, I noticed a few things about file extensions.


The file extensions present in our data dump were pdf, PDF, jpg, jpeg, tiff, tif, TIF, png, ctx, csv, pub, ppt, pptx, xls, xlsx, doc, docx, gif, and txt. Of these, only some of them (jpeg, tiff, png, tif, and TIF) had any documents containing multiple files.

Because of this, the program is only set up to be able to combine those file types into single PDFs. It may work for some other types of image files; in theory, anything supported by Pillow should work, but I have not tested it. If you need to combine other file types, that functionality will have to be added to the program. I would be happy to assist with this; send me a message and I'll see what I can do!

If you are having other issues, it might be helpful to test the program on only a subset of file extensions at a time. You can do this by first extracting the file extension from the file name and then adding if statements. Again, if you need this functionality, I'd be happy to help you add it. Let me know.