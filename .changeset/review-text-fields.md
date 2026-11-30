---
"shaft": patch
---

A review no longer fails to post when the model sends a summary field as a list or leaves it out (`text.replace is not a function`). Such a field becomes text, and a confidence outside 0 to 100 is clamped.
