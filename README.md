# 403-bypass
 
A robust Bash script designed to bypass **HTTP 403 Forbidden** errors by exploiting path normalization, header spoofing, method variations, and encoding tricks. It probes various ways a web server or Web Application Firewall (WAF) might interpret a URL differently than the blocking layer.

## ✨ Features

*   🧠 **Path Normalization Tests**: Exploits quirks like double slashes (`//`), dot segments (`./`), trailing spaces (`%20`), tabs (`%09`), and empty query strings.
*   🎭 **Header Spoofing**: Injects headers mimicking internal proxies and trusted clients (e.g., `X-Forwarded-For`, `True-Client-IP`, `CF-Access-Client-Id`, `X-Amzn-Trace-Id`).
*   🔄 **Method Fuzzing**: Tests non-standard HTTP methods (`PUT`, `DELETE`, `PATCH`, `PROPFIND`, `MKCOL`, `TRACE`) which often have looser ACLs.
*   🔐 **Auth & Cookie Spoofing**: Simulates basic auth, bearer tokens, and admin cookies to trick simple gatekeepers.
*   🌍 **Encoding Tricks**: Includes Double-URL Encoding (`%252e`), CRLF (`%0d%0a`), and Unicode Normalization checks.
*   🕰️ **Wayback Machine Integration**: Uses `archive.org` API to check if cached content exists.
*   📊 **Smart Console Output**: Highlights successful bypasses (**200 OK**) and redirects (**3xx**) in **Green** for easy scanning.

## 📋 Prerequisites

Ensure you have the following installed on your system:

*   `bash` (3.2+)
*   `curl` (7.0+)
*   `jq` (for JSON parsing, though the script handles its absence gracefully)
*   `figlet` (Optional, for the pretty banner)

**Install dependencies (Ubuntu/Debian):**
```bash
sudo apt update && sudo apt install bash curl jq figlet -y
```

**Install dependencies (macOS):**
```bash
brew install jq figlet
```

## 🚀 Installation

Clone the repository or copy the script directly.

```bash
git clone https://github.com/4mm47/403-bypass.git
cd 403-bypass-Expanded
chmod +x 403-bypass.sh
```

## 🛠 Usage

Run the script with a base URL and a protected path.

```bash
./403-bypass.sh https://target.com/admin/dashboard
```

### Arguments
| Argument | Description | Example |
| :--- | :--- | :--- |
| `$1` | Base URL (include `http://` or `https://`) | `https://example.com` |
| `$2` | Target path to probe | `/admin`, `/login.php` |

## 🧪 How It Works

The script automates several common WAF bypass techniques:

1.  **Normalization Bugs**: Servers like Nginx and Apache normalize paths uniquely. Using `//` or `./` can sometimes bypass strict regex patterns in firewalls.
2.  **Header Confusion**: Many proxies prioritize headers like `X-Original-URL` or `X-Forwarded-For`. If misconfigured, they may trust `127.0.0.1` or internal ranges.
3.  **Extension Sniffing**: Trying `path.html` or `path.php` can reveal if a static asset handler is blocking dynamic routing rules.
4.  **Method Differences**: Some firewalls only inspect `GET` and `POST`. Methods like `OPTIONS` or `TRACE` might pass through.

## 🎨 Output Legend

*   🟢 `[+] 200 OK` : **Success!** The bypass worked.
*   🔵 `[ ] 301/302` : **Redirect.** Might be following to the actual content.
*   ⚫ `[ ] 403` : Still forbidden.
*   ⚪ `[ ] 404` : Resource moved or doesn't exist.

*(Use arrow keys or scroll to see all tests)*

## ⚠️ Limitations

*   **Session Dependent**: If the 403 is due to lack of a valid session token (cookie), this script may not break through unless you manually inject a valid cookie.
*   **Advanced WAFs**: Modern solutions like Cloudflare Bot Protection or AWS WAF may detect and block scripted `curl` requests regardless of headers.
*   **Case Sensitivity**: While included, many modern servers are case-insensitive; however, legacy IIS servers often aren't.

## 📝 Notes

*   The script attempts to parse JSON from the Internet Archive. If `jq` is not installed, it prints raw JSON for debugging.
*   All requests use `-k` (skip SSL verification) to avoid certificate issues during rapid probing. Remove `-k` if your target requires strict SSL.

## 📄 License

MIT License. See `LICENSE` for details.

## 👤 Author

Created by **4mm47**

Enjoy breaking out of 403s! 🔓
