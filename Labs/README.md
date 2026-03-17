# Linux Intro Lab

This version is aligned to the slide examples.

## Key files used in slides
- `folder4/note.txt`
- `folder1/passwords.txt`
- `documents/todo.txt`
- `access.log`

## Commands from the slides
```bash
ls
ls folder4
cd folder4
pwd
cat note.txt
cat /home/john/folder4/note.txt
find -name passwords.txt
find -name "*.txt"
grep "81.143.211.90" access.log
grep "john" access.log
```

## Notes
- `folder4/note.txt` contains `Hello World`
- `folder1/passwords.txt` exists for the `find` example
- `access.log` contains the same IP and flag text shown in the slides
```
