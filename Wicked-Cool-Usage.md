Got any wicked cool usage of spark up your sleeve? Drop your code snippets here.

### Number of commits in a repo, by author
```bash
git shortlog -s |
    cut -f1 |
    tr "\n" ',' |
    sed 's/ //g' |
    spark
```

### Total run time of processes ###
```bash
ps -e | 
    tail -n +2 | 
    cut -c 16-23 | 
    sed -e "s/$/))))/" -e "s/:/ + (60 * (/" -e "s/:/ + (60 *(/" | 
    bc | 
    tr "\n" ',' | 
    spark
```