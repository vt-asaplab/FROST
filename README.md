# Efficient Single-Round Obfuscation of Search and Result Patterns in Searchable Encryption

This is the full implementation for our [FROST](https://eprint.iacr.org/2026/1471.pdf).

**WARNING**: This is an academic proof-of-concept prototype and has not received careful code review. This implementation is NOT ready for production use.

# Required Libraries

1. [GMP 6.3.0](https://gmplib.org)

2. [NTL v11.6.0](http://www.shoup.net/ntl/download.html)

You can run the script file **auto_setup.sh** (user needs root permission) to automatically install the required libraries. 
```
./auto_setup.sh
```
Followed by:
 ```
source ~/.bashrc
```
# Dataset

1. Download Enron email dataset at: https://www.cs.cmu.edu/~enron/, then extract to obtain the folder **maildir**.
2. Download Wiki dataset at [Wikipedia database backup dump](https://dumps.wikimedia.org/): https://dumps.wikimedia.org/enwiki/latest/enwiki-latest-pages-articles.xml.bz2, then use [WikiExtractor](https://github.com/attardi/wikiextractor) to extract articles in JSON format (with Python version 3.8–3.10 to avoid errors due to compatibility issues):
```
python3 -m wikiextractor.WikiExtractor enwiki-latest-pages-articles.xml.bz2 --json -o extracted
```
Finally, execute the python script in ``scripts/extract_random.py`` to randomly sample 500K documents, excluding the empty ones without any keywords. 

# Build & Compile

Go to the folder **frost** then execute:
``` 
make -j8
```
This is going to create an executable file named ``main`` in the folder **frost**.

## Testing

- Go to the directory **frost** and launch the executable file `main`:

```
./main [-d <path_to_dataset_directory>] [-m <Bloom_filter_size>] [-n <number_of_documents>]
```

For example:
```
./main -d ./maildir 
```

By default, it starts the process with default parameters Bloom_filter_size = 2912 and number_of_documents = 1024. 

- Wait for the initialization process to finish, then enter a keyword to perform a search (e.g., "security" without quotes). When keyword search is complete, it outputs processing latency and bandwidth overhead of keyword search for the true positive rate TPR = 0.95 w.r.t various false positive rates FPR = {0.025, 0.05, 0.1, 0.15, 0.2}. 

## Citing

If the code is found useful, we would be appreciated if our paper can be cited with the following bibtex format: 

```bibtex
@inproceedings{frost2026,
    author = {Le, Tung and Hoang, Thang},
    title = {Efficient Single-Round Obfuscation of Search and Result Patterns in Searchable Encryption},
    year = {2026},
    doi = {10.1145/3830454.3832727},
    booktitle = {Proceedings of the 2026 ACM SIGSAC Conference on Computer and Communications Security},
    pages = {1910–1924},
    location = {The Hague, Netherlands}
}
```

# Further Information
For any inquiries, bugs, and assistance on building and running the code, please contact me at [tungle@vt.edu](mailto:tungle@vt.edu?Subject=[FROST]%20Inquiry).
