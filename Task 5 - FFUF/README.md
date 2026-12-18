# FFUF Web Content Discovery – Task

## 1. AIM

To perform web content discovery using FFUF (Fuzz Faster U Fool), understand its fuzzing capabilities, and learn how to identify potential directories and files, filter HTTP responses, control request rates, and save scan results.

## 2. SOFTWARE REQUIRED

- Kali Linux (Oracle VirtualBox)
- FFUF v2.1.0-dev
- DIRB Wordlist (`common.txt`)
- Terminal

## 3. TASK PERFORMED

### 3.1 FFUF Version Check

Verified the installed FFUF version and confirmed that the tool was available in Kali Linux.

**Command:**
```bash
ffuf -V
```

**Output:** FFUF version 2.1.0-dev.

Screenshot 1: FFUF version verification.

### 3.2 FFUF Help Menu

Displayed the help menu to understand available options, HTTP parameters, general options, and fuzzing features.

**Command:**
```bash
ffuf -h
```

Screenshot 2: FFUF help menu displaying available options.

### 3.3 Basic Directory Discovery

Performed basic web content discovery using the DIRB common wordlist. The `FUZZ` keyword was used as a placeholder for directory and file names.

**Command:**
```bash
ffuf -w /usr/share/wordlists/dirb/common.txt -u https://<domain-name>/FUZZ
```

The scan processed 4,614 entries. Multiple responses returned HTTP 403 Forbidden.

Screenshots 3.1 and 3.2: Beginning and ending points of the basic directory discovery scan.

### 3.4 Directory Discovery with File Extensions

Used FFUF's extension option to test common file extensions such as PHP, HTML, and TXT.

**Command:**
```bash
ffuf -w /usr/share/wordlists/dirb/common.txt -u https://<domain-name>/FUZZ -e .php,.html,.txt
```

The scan tested candidate paths with the specified extensions. Several responses returned HTTP 403.

Screenshot 4.1: Extension-based fuzzing results.

### 3.5 Filtering HTTP Status Codes

Used the status-code filtering option to exclude HTTP 404 Not Found responses from the displayed results.

**Command:**
```bash
ffuf -w /usr/share/wordlists/dirb/common.txt -u https://<domain-name>/FUZZ -fc 404
```

The results continued to show HTTP 403 responses, while 404 responses were filtered.

Screenshots 5.1 and 5.2: HTTP status filtering results.

### 3.6 Matching Specific HTTP Status Codes

Used the matching option to display selected HTTP status codes during fuzzing.

**Command:**
```bash
ffuf -w /usr/share/wordlists/dirb/common.txt -u http://127.0.0.1/FUZZ -mc 200,301,302,403
```

The local test returned 4,614 errors, indicating that the local web service was not responding successfully during this execution.

Screenshot 6: HTTP status-code matching command and output.

### 3.7 Saving FFUF Results in JSON Format

Configured FFUF to save scan output in JSON format for documentation and further analysis.

**Command:**
```bash
ffuf -w /usr/share/wordlists/dirb/common.txt -u http://<domain-name>/FUZZ -o ffuf-results.json -of json
```

The scan generated results in the specified JSON output format.

Screenshots 7.1 and 7.2: JSON output configuration and scan results.

### 3.8 Rate Limiting

Used the rate option to control the number of HTTP requests sent per second.

**Command:**
```bash
ffuf -w /usr/share/wordlists/dirb/common.txt -u http://<domain-name>/FUZZ -rate 5
```

The request rate was configured to a maximum of 5 requests per second.

Screenshot 8: FFUF rate-limiting configuration.

### 3.9 Setting Maximum Execution Time

Configured FFUF to stop the scan after a specified maximum execution time.

**Command:**
```bash
ffuf -w /usr/share/wordlists/dirb/common.txt -u http://<domain-name>/FUZZ -maxtime 60
```

The maximum execution time was set to 60 seconds.

Screenshot 9: Maximum execution time configuration.

### 3.10 Recursive Directory Discovery

Explored FFUF's recursive fuzzing capability with a maximum recursion depth of two levels.

**Command:**
```bash
ffuf -w /usr/share/wordlists/dirb/common.txt -u http://<domain-name>/FUZZ -recursion -recursion-depth 2
```

The scan processed the wordlist and returned multiple HTTP 403 responses.

Screenshots 10.1 and 10.2: Recursive directory discovery execution and output.

## 4. FINDINGS

| Parameter | Result | Observation |
|---|---|---|
| FFUF Version | 2.1.0-dev | Tool successfully installed |
| Wordlist | common.txt | 4,614 entries processed |
| HTTP 403 | Observed | Access Forbidden responses |
| HTTP 404 | Filtered in Command 5 | Not Found responses excluded |
| JSON Output | Configured | Results saved in JSON format |
| Rate Limit | 5 requests/sec | Request rate configured |
| Maximum Time | 60 seconds | Execution time configured |
| Recursion Depth | 2 | Recursive fuzzing configured |
| Localhost Scan | 4,614 errors | Local web service was unavailable or not responding successfully |

No confirmed vulnerable directory or security vulnerability was established from these results.

## 5. COMMANDS SUMMARY

| Command | Purpose |
|---|---|
| `ffuf -V` | Check FFUF version |
| `ffuf -h` | Display help menu |
| `ffuf -w <wordlist> -u <URL>/FUZZ` | Basic content discovery |
| `-e .php,.html,.txt` | Test common file extensions |
| `-fc 404` | Filter HTTP 404 responses |
| `-mc 200,301,302,403` | Match selected HTTP status codes |
| `-o ffuf-results.json -of json` | Save results in JSON format |
| `-rate 5` | Control request rate |
| `-maxtime 60` | Set maximum execution time |
| `-recursion -recursion-depth 2` | Enable recursive fuzzing |

## 6. OBSERVATIONS

- FFUF was successfully installed and executed in Kali Linux.
- The DIRB `common.txt` wordlist was used for web content discovery.
- HTTP 403 Forbidden responses were frequently observed.
- Repeated response sizes suggest that the server may have returned a common access-denied response.
- HTTP status filtering and matching options helped control the displayed results.
- JSON output provided a structured format for scan documentation.
- Rate limiting and execution-time options provided control over scan behavior.
- The localhost test encountered errors, suggesting that a functioning local web server was required for successful testing.

## 7. LIMITATIONS

- The scan was limited to the selected wordlist.
- Only basic web content discovery techniques were explored.
- HTTP 403 responses did not confirm the existence of accessible directories.
- The local web server was not successfully responding during the localhost test.
- No vulnerabilities were confirmed.
- The results represent the conditions at the time of testing.

## 8. CONCLUSION

This task provided practical experience with FFUF for web content discovery and fuzzing. I learned how to use wordlists, perform basic directory discovery, test common file extensions, filter and match HTTP status codes, save results in JSON format, control request rates, set execution-time limits, and perform recursive fuzzing.

The task improved my understanding of web reconnaissance and the importance of interpreting HTTP responses accurately. It also demonstrated that HTTP 403 responses should not be treated as confirmed vulnerabilities.

**Task:** Cybersecurity Internship – FFUF  
**Tool:** FFUF v2.1.0-dev  
**Wordlist:** DIRB common.txt  
**Target:** `<domain-name>`

*Testing was performed within the assigned internship scope.*
