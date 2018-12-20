It can easily be done by adding columns to the file using the `sed` command.

## CSV
```shell
sed -i '1s/^/column1,column2,column3\n/' *.csv
```

## TSV
```shell
sed -i '1s/^/column1\tcolumn2\tcolumn3\n/' *.tsv
```

## PSV
```shell
sed -i '1s/^/column1|column2|column3\n/' *.psv
```