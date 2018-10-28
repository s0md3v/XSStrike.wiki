```
usage: xsstrike.py [-h] [-u TARGET] [--data DATA] [-t THREADS]
                   [--fuzzer] [--update] [--timeout] [--params] [--crawl]
                   [--skip-poc] [--skip-dom] [--headers] [-d DELAY]

optional arguments:
  -h, --help            show this help message and exit
  -u, --url             target url
  --data                post data
  -t, --threads         number of threads
  -l, --level           level of crawling
  --fuzzer              fuzzer
  --update              update
  --timeout             timeout
  --params              find params
  --crawl               crawl
  --skip-poc            skip poc generation
  --skip-dom            skip dom checking
  --headers             add headers
  -d, --delay           delay between requests
```

### Scan a single URL
Option: `-u` or `--url`

Test a single webpage which uses GET method.

`python xsstrike.py -u "http://example.com/search.php?q=query"`

#### Supplying POST data

`python xsstrike.py -u "http://example.com/search.php" --data "q=query"`

### Crawling
Option: `--crawl`

Start crawling from the target webpage for targets and test them.

`python xsstrike.py -u "http://example.com/page.php" --crawl`

### Crawling depth
Option: `-l` or `--level` | Default: `2`

This option let's you specify the depth of crawling.

`python xsstrike.py -u "http://example.com/page.php" --crawl -l 3`

### Find hidden parameters
Option: `--params`

Find hidden parameters by parsing HTML & bruteforcing.

`python xsstrike.py -u "http://example.com/page.php" --params`

### Supply HTTP headers
Option: `--headers`

This option will open your text editor (default is 'nano') and you can simply paste your HTTP headers and press `Ctrl + S` to save.

![headers demo](https://image.ibb.co/jw5NgV/Screenshot-2018-10-27-18-45-32.png)

### Skip POC Generation
Option: `--skip-poc`

You can use this option if you fine the POC generation feature irritating or error prone.

`python xsstrike.py -u "http://example.com/search.php?q=query" --skip-poc`

### Skip DOM Scanning
Option: `--skip-dom`

You may want to skip DOM XSS scanning while crawling to save you time.

`python xsstrike.py -u "http://example.com/search.php?q=query" --skip-dom`