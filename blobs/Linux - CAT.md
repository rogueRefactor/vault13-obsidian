short for concatination -> takes in -> blurts out.

```bash
cat << "delimiter"
put anything here
it goes inside std in
and cat just blurts it out in std out
until the delimiter
delimiter
```

```output
put anything here
it goes inside std in
and cat just blurts it out in std out
until the delimiter
```


you can even direct the std out to a certain file.

```bash
cat > output.txt << "delimiter"
now all the text is directed to output.txt
if we cat the output.txt file right now,
we will see this text inside
lol
```

```bash
cat input.txt > output.txt  // replaces output.txt with input.txt
```

```bash
cat input.txt >> output.txt // appends input.txt to output.txt
```


### 1. `>` overwrites, `>>` appends

```bash
cat a.txt > b.txt
```

Replaces `b.txt`.

```bash
cat a.txt >> b.txt
```

Adds to the end of `b.txt`.

### 2. Never write into the same file you are reading

Bad:

```bash
cat file.txt > file.txt
```

This empties the file before `cat` can read it.

Also bad:

```bash
cat file.txt >> file.txt
```

Can duplicate forever or behave badly.

### 3. `cat` reads files if filenames are given

```bash
cat file.txt
```

reads `file.txt`.

```bash
cat
```

reads from keyboard/stdin until `Ctrl+D`.

### 4. Redirection is done by the shell, not by `cat`

In this:

```bash
cat < input.txt > output.txt
```

`cat` does not know about `<` or `>`. The shell connects:

```text
input.txt -> cat -> output.txt
```

### 5. Use quotes for filenames with spaces

```bash
cat "my file.txt"
```

Without quotes, the shell treats it as two arguments.

### 6. Use `less` for large files

```bash
less bigfile.log
```

`cat bigfile.log` dumps everything into the terminal.

### 7. Useful flags

```bash
cat -n file.txt
```

Show line numbers.

```bash
cat -A file.txt
```

Show hidden characters like tabs, line endings, etc.

```bash
cat -s file.txt
```

Collapse repeated blank lines.