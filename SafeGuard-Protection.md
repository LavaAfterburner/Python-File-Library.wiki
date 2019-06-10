# The SafeGuard

The SafeGuard is a class used to avoid dangerous mishaps (e.g. "delete the c drive please"). It's enabled by default
It protects you from the following operations on folders that are "low level":

 - Delete
 - Deleting files
 - Deleteif files
 - Collapsing sub folders
 - Moving the folder
 - Renaming files
 - Renaming sub folders

---
To **disable** the SafeGuard, add the following code at the beginning of your prorgam:
```python
import lf

lf.SafeGuard.disable()
```

