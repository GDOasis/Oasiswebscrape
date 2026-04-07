# Code Review Notes

## Scope Reviewed
- `web_scraper.py`
- `README.md`
- `requirements.txt`

## Summary
The project is a clean minimal starter scraper, but it is currently fragile for production use and has a few correctness/usability mismatches between docs and behavior.

## Findings

### 1) Network call has no timeout and no exception handling (High)
`requests.get(url)` is called without a timeout and without handling `RequestException`. A slow or unreachable endpoint can hang or crash the script.

**Why this matters**
- Reliability issue in automation and CI usage.
- Unclear user experience when DNS/SSL/connection errors occur.

**Recommendation**
- Use `requests.get(url, timeout=10)`.
- Wrap request in `try/except requests.exceptions.RequestException` and print a user-friendly error.
- Consider non-zero process exit codes on failures.

### 2) Success path assumes parser always receives useful HTML (Medium)
The script parses any `200` response body as HTML and extracts anchors without checking content-type.

**Why this matters**
- JSON/text/binary payloads are not valid scrape targets and can return meaningless output.

**Recommendation**
- Check `response.headers.get("Content-Type", "")` includes `text/html` before parsing.

### 3) Link extraction prints empty and non-http links (Medium)
Current output prints every anchor `href`, including `None`, empty strings, fragments (`#`), and JavaScript pseudo-links.

**Why this matters**
- Output quality is noisy and less usable.

**Recommendation**
- Filter out falsey values and skip `#`, `javascript:`, `mailto:`, etc.
- Optionally normalize relative URLs with `urllib.parse.urljoin`.

### 4) README behavior description is inaccurate (Low)
README says the script scrapes "all content", but implementation only prints link hrefs.

**Why this matters**
- Mismatch can confuse users and maintainers.

**Recommendation**
- Update README wording to explicitly describe "extracts links".

### 5) Dependency versions are dated (Low)
Pinned versions in `requirements.txt` are old, which can include bug/security fixes missed in newer releases.

**Recommendation**
- Refresh pins to currently supported versions and retest.
- If reproducibility is required, use a lockfile workflow and periodic dependency updates.

## Suggested Next Step
Prioritize finding #1 first (timeout + exception handling), then #3 (output filtering), and finally align docs.
