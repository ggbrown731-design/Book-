# Defragment fragmented/dashed prose into cleaner sentences.  
# Paste your text into RAW_TEXT below and run.  
  
import re  
  
RAW_TEXT = """  
The—the—world—is—gone.  
There—there—is—nothing—but—the—scratch.  
I—I—am—gone.  
There—there—is—no—Charm.  
There—there—is—only—this.  
This—cold.  
This—still.  
""".strip()  
  
def defragment(text: str) -> str:  
    # 1) Replace any run of dashes (em/en/hyphen) with a single space  
    text = re.sub(r'[‒–—-]+', ' ', text)  
  
    # 2) Collapse immediate repeated words (case-insensitive): "there there" -> "there"  
    #    Do this per line so we don't accidentally merge across line breaks.  
    def collapse_line(line: str) -> str:  
        return re.sub(r'\b([A-Za-z]+)(\s+\1\b)+', r'\1', line, flags=re.IGNORECASE)  
    text = "\n".join(collapse_line(line) for line in text.splitlines())  
  
    # 3) Normalize multiple spaces and tidy spaces before punctuation  
    text = re.sub(r'[ \t]+', ' ', text)  
    text = re.sub(r'\s+([.,;:!?])', r'\1', text)  
    # 4) Optional: collapse multiple blank lines  
    text = re.sub(r'\n{3,}', '\n\n', text).strip()  
  
    return text  
  
print(defragment(RAW_TEXT))  
