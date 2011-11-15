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

### Letter frequencies in a text file ###
```bash
cat <file> | 
    awk -vFS="" '{for(i=1;i<=NF;i++){ if($i~/[a-zA-Z]/) { w[tolower($i)]++} } }END{for(i in w) print i,w[i]}' | 
    sort |
    cut -c 3- |
    tr "\n" ',' |
    spark
```