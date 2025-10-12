to import libraries you can do the following:

A: you want to import a library but you want that the library imported from that file only imports from the file you're importing to
```
import! "somefile"
```

B: you want to import a library to be that when you import the file it imports the library, it also imports the library
```
import "somefile"
```

You can import C libraries and Calcium libraries, both works