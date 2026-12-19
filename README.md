 ## What the Project Does?

`text_file_utility_26011CSEAI0054.c` is a menu-driven C program for basic text-file operations using standard C file I/O (`fopen`, `fgets`, `fputs`, `fprintf`, and `fclose`). It supports three operations:

1. **Copy a file** — Copies the contents of one text file to a destination file line by line.
2. **Merge two or more files** — Combines two or more source text files into a single destination file.
3. **Line-numbered copy** — Writes a copy of a text file with each line prefixed by `1: `, `2: `, `3: `, and so on.

To keep file handling safe and reliable, the program:
- Streams text in fixed-size 1024-byte chunks with `fgets` to prevent buffer overflows.
- Checks that every `fopen` call returns a non-`NULL` pointer before reading or writing.
- Handles read and write errors gracefully using `ferror` and return-value checks on `fputs`/`fprintf`.
- Calls `fclose` on every opened file stream across both normal and error paths to prevent resource leaks.

## How to Compile and Run

### Windows
```cmd
gcc -Wall -Wextra text_file_utility_26011CSEAI0054.c -o text_file_utility_26011CSEAI0054.exe
text_file_utility_26011CSEAI0054.exe
```

### macOS
```bash
gcc -Wall -Wextra text_file_utility_26011CSEAI0054.c -o text_file_utility_26011CSEAI0054
./text_file_utility_26011CSEAI0054
```

### Ubuntu Linux
```bash
gcc -Wall -Wextra text_file_utility_26011CSEAI0054.c -o text_file_utility_26011CSEAI0054
./text_file_utility_26011CSEAI0054
```

## Sample Input and Output

Assume two sample input files exist in the same folder:

**`file1.txt`**
```text
Hello world
Second line
```

**`file2.txt`**
```text
Third line
Fourth line
```

### Program Execution

```text
1. Copy file
2. Merge files
3. Line-numbered copy
4. Exit

Enter choice (1-4): 1
Enter source file: file1.txt
Enter destination file: copy.txt
File copied successfully.

Enter choice (1-4): 2
How many files to merge (2 or more): 2
Enter destination file: merged.txt
Enter source file 1: file1.txt
Enter source file 2: file2.txt
Files merged successfully.

Enter choice (1-4): 3
Enter source file: merged.txt
Enter destination file: numbered.txt
Line-numbered file created successfully.

Enter choice (1-4): 4
Exiting.
```

### Resulting Output Files

**`copy.txt`**
```text
Hello world
Second line
```

**`merged.txt`**
```text
Hello world
Second line
Third line
Fourth line
```

**`numbered.txt`**
```text
1: Hello world
2: Second line
3: Third line
4: Fourth line
```
