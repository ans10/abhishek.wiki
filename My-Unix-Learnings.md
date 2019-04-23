1. How to find lines with a particular pattern and then replace the pattern and paste it to another file (When using sed all of this can be done in place by using `-i` command)?

``` cat file.txt | grep 'pattern' | sed -En "s/pattern//p" > file.txt ```

2. How to find delete the empty lines from a file?

```sed -i '/^$/d' file.txt```