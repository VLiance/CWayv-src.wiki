
> **For IDE project, you can connect the CWayv Compiler to assist you while editing "cw" files.** 

## Assist Functions:

### FileSave(sFile)
> Send a file saving status to Update is content on compiler side.

### LineChange(sFile, nLineStart, nLineEnd)
> Update file part on compiler side.

### GetRelScope(sFile, nLineNo, sExpression)
> Used for autocompletion. Get vars list from starting expression. Example:"oMyClass." -> get vars list from oMyClass