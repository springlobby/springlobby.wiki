## Code style
Use [clang-format](http://clang.llvm.org/docs/ClangFormat.html) to format your code:
`clang-format -i sourcefile.cpp`
or add a pre-commit hook like [this](https://github.com/springlobby/springlobby/blob/master/git-hooks/pre-commit)

## git hints
Split commits! If you change logic and do format code, make two commits, one with the logic change(s) and one with format changes. Else reviewing code becomes impossible. Git allows to select which lines of a changed files are commited.

[[CrossCompile]]

## General hints

Try to avoid platform specific #ifdefs, if its used to often many code will be untested as springlobby runs on (atm) three platforms. Its horrible to maintain such code.

Don't call gui functions from threads, this will cause crashes / weird behaviour / bad bugs in most cases!

Keep it simple, stupid. (KISS)

Reuse existing code!

Try to avoid c++ templates, they mostly cause problems (not all compilers support them probably, see wxWidgets guidelines for example: http://www.wxwidgets.org/develop/coding-guidelines/)

[[Featuresgoals]]
