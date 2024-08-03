# Overview

If you think you've found some unintended behavior or something isn't working right, then it very well may be a bug.
Reporting bugs is the best way to bring attention to the problem. To report a bug, follow the steps below.

# Steps

To aid in your understanding, I will use an example bug and follow along with each step. The example bug will be that
functions with no parameters don't work.

1. Check the [using mint](Using-mint) wiki page to make sure the behavior isn't intended
    - For our example, functions with no parameters is described and is supposed to work, but it doesn't
2. Check [existing issues](https://github.com/Eric-McKinney/mint/issues) to see if anyone else has submitted a report for the same bug
    - If an issue already exists, read it and add any additional information you may have in a comment and then you're done
3. Learn what you can about the bug (how to reproduce it, when/why it happens, etc.)
    - Luckily in our example, a function with no parameters fails 100% of the time no matter the name of the function or previous inputs
4. Create an issue on the [mint github](https://github.com/Eric-McKinney/mint) by clicking the "Issues" tab, click "New Issue" in the top right,
  and then choose the "Bug report" template
5. Fill out the template
    1. Replace "[BUG_CONTEXT_HERE]" in the title with a short description of the bug
    2. Fill out the description including details like what you were trying to do and what happened when you tried it
    3. Fill out the steps to reproduce. Be specific and make sure that it works when you follow them yourself
    4. Describe the expected behavior of what you were trying to do (i.e. if there wasn't a bug)
    5. Include screenshots, your system details, and any additional context
        - Find the mint version you are using by running `mint --version`
        - Include screenshots by simply pasting them into the text box
        - Format your report using [markdown syntax](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
        - Preview your report by clicking the "preview" tab at the top of the text box
6. When the report is complete, click "Submit new issue" and you're done

# Example report

![image](https://github.com/user-attachments/assets/861c03be-ff86-4e84-9263-23e8ffcdab31)

![image](https://github.com/user-attachments/assets/e0ae51ba-3a17-4e3f-b1f6-4712ff18b849)
