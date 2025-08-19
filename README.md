# git_principle
In one sentence, git is an object-database.   
The identifier of an object is a SHA-1 Hash, e.g. d670460b4b4aece5915caf5c68d12f560a9fe3e4.       
The content of an object could be compressed from the content of a file/the structure of a directory/the metadata of a commit.      
```
object
identifier of object:       SHA-1 Hash
content of object:          compressed content of that file/directory/commit
```
## objects
- blob object    
- tree object      
- commit object

## 1. init
`git init`    

## 2. object type: blob-object
```
git hash-object -w file.txt

git cat-file -p 2c179f8ee7afb50a11a3254328e67bd93a36badc (content)
git cat-file -t 2c179f8ee7afb50a11a3254328e67bd93a36badc (type)

```

## 3. object type: tree-object
```
git update-index --add file.txt     (only file)
git update-index --add code/hash.c  (directory and file)
git ls-files --stage
git write-tree
(5aabd299132184afc5c532eae87048372189ce39)
```

## 4. object type: commit-object
```
git commit-tree 5aab -m "initial commit" -p 3fef
(2e6133755286d2eef121aa7fd0bcdc3948501dd6)
git log 2e61
```

## 5. references
```
git update-ref refs/heads/branch_1 2e61

git symbolic-ref HEAD refs/heads/branch_1 (switch to branch_1)

git log
```

## 6. tag
```
git tag version_1 2fef
git show version_1
```
