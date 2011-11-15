Got any wicked cool usage of spark up your sleeve? Drop your code snippets here.

### Number of commits in a repo, by author
```bash
git shortlog -s |
    cut -f1 |
    tr "\n" ',' |
    sed 's/ //g' |
    spark
```