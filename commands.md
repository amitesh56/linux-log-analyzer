# Linux Log Analyzer – Commands Used

## Task 1: Viewing Log Files

```bash
less web.log
head -n 3 web.log
tail -n 2 web.log
```
## Task 2: Extracting Fields

```bash
awk '{print $1}' web.log
awk '{print $2}' web.log
awk '{print $4}' web.log
awk '{print $4, $5}' web.log
```
## Task 3: Filtering Error Status Codes (4xx / 5xx)

```bash
grep "4" web.log | awk '{print $5}'
grep "5" web.log | awk '{print $5}'
grep -E "4|5" web.log | awk '{print $5}' | wc -l
```
## Task 4: Cleaning Logs
```bash
sed 's/GET/FETCH/' web.log
awk '{print $2, $3, $4, $5}' web.log
sed 's/GET/FETCH/' web.log | awk '{print $2, $3, $4, $5}' | tee clean.txt

```
## Task 5: Sorting and Removing Duplicates
```bash
sort web.log
sort web.log | uniq
sort web.log | uniq | tee cleanfile.txt
```
## Task 6: File & Permission Operations
```bash
find . -name "*.log"
stat web.log
ls -l web.log
chmod 444 web.log
```
## Task 7: Text Transformation
```bash
awk '{print $4}' web.log | tr 'a-z' 'A-Z'
sed 's|/|_|g' web.log
```
## Task 8: Extract Unique Error URLs
```bash
awk '$5 ~ /^[45]/ {print $4}' web.log | sort -u | tee error_urls.txt
```
