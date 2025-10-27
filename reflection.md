1. Which issues were the easiest to fix, and which were the hardest? Why?
Sol : The easiest fixes were mechanical style issues like C0304: Final newline missing or W0611: Unused import, as they just required adding or deleting a line. The hardest was W0603: Using the global statement because its true fix required a major architectural refactor into an object-oriented class.

2. Did the static analysis tools report any false positives?
Sol : No, the tools reported zero false positives in this instance. Every warning, from critical security holes (W0123: eval-used) to simple style issues (C0103: invalid-name), pointed to a valid area for improvement that directly contributed to a better, safer, or more readable final program.

3. How would you integrate static analysis tools into your actual software development workflow?
Sol : Integrate tools directly into your IDE for real-time feedback as you code. Also, use pre-commit hooks to automatically run linters before every commit, blocking bad code. Finally, add a "linting" job to your CI/CD pipeline to fail any build that doesn't meet quality standards.

4. What tangible improvements did you observe in the code quality, readability, or potential robustness after applying the fixes?
Sol : Robustness improved significantly. The code no longer crashes on invalid input (like asking for a non-existent item) and now validates all quantities, preventing negative stock. Most importantly, the eval() security hole was patched, making the code fundamentally safer.
