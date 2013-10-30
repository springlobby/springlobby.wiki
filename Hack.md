## Code style
Use [astyle](http://astyle.sourceforge.net/) to format your code:
`astyle --style=linux --indent=force-tab`
or add a pre-commit hook like [this](https://github.com/spring/pr-downloader/blob/master/git-hooks/pre-commit)

## git hints
Split commits! If you change logic and do format code, make two commits, one with the logic change(s) and one with format changes. Else reviewing code becomes impossible. Git allows to select which lines of a changed files are commited.

[[CrossCompile]]