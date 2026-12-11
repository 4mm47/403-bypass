Bypass-403

A Bash script designed to bypass HTTP 403 Forbidden errors by exploiting path normalization, header spoofing, method variations, and encoding tricks. It tests various ways a web server or WAF might interpret a URL differently than the firewall blocking it.

Features
Path Normalization Testing: Tests double slashes (//), dot segments (./), and trailing characters (%20, %09, ?, #).
Header Spoofing: Fakes internal IP headers (X-Forwarded-For, X-Real-IP) and Cloudflare/AWS specific headers to trick proxies into thinking the request is trusted.
Method Fuzzing: Tries PUT, DELETE, PATCH, PROPFIND, etc., which are often less restricted than GET/POST.
Encoding Tricks: Double-URL encoding (%252e), CRLF injection, and Unicode normalization checks.
Extension Sniffing: Appends .html, .php, .json to see if the server serves static files despite the block.
Wayback Machine Integration: Checks if the Internet Archive has a cached version of the blocked page.
Smart Output: Highlights successful responses (200 OK) and redirects (3xx) in Green.
Requirements
bash
curl
jq (for parsing Wayback Machine JSON; falls back gracefully if missing)
figlet (optional, for the banner)
Installation
bash
Download
Copy
git clone https://github.com/yourusername/bypass-403.git
cd bypass-403
chmod +x bypass-403.sh
Usage
bash
Download
Copy
./bypass-403.sh <URL> <PATH>
Examples

Basic Usage:

bash
Download
Copy
./bypass-403.sh https://example.com /admin

With Custom Headers:
The script automatically injects common proxy headers. You can also add your own by editing the run_test calls in the script.

How It Works
Baseline: Sends the original request to establish a baseline status code.
Path Variations: Tries different ways of writing the same path (e.g., /admin/ vs /./admin/).
Header Injection: Adds headers like X-Forwarded-For: 127.0.0.1 to mimic internal traffic.
Method Switching: Attempts to access the resource using TRACE, OPTIONS, or PUT.
Archive Check: Queries archive.org to see if the content exists in history.
Output Legend
🟢 [+] 200: Success! The bypass worked.
🔵 [ ] 3xx: Redirect. Might lead to the actual content.
⚪ [ ] 403/404: Blocked or Not Found.
Limitations
Does not work if the server requires a valid session cookie or complex authentication.
Some advanced WAFs (like Cloudflare Bot Fight Mode) may still block requests even with spoofed headers.
Depends on the target server's specific configuration (Nginx, Apache, IIS behave differently).
License

MIT

Author

4mm47

Note: This tool is for educational and penetration testing purposes. Use responsibly.
