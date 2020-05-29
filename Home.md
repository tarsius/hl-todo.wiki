FAQ and Common Issues
=====================

Apparent incompatiblity with `tex-mode` and AucTeX
--------------------------------------------------

`tex-mode` and `Tex-latex-mode` may discard font-lock keywords that
were added by third-party packages like `hl-todo`.  Our keywords
therefore have to be forcefully reinstated using:

```elisp
(add-hook 'TeX-update-style-hook 'hl-todo-mode)
```

Also see [#26](https://github.com/tarsius/hl-todo/issues/26#issuecomment-546637535),
and https://debbugs.gnu.org/cgi/bugreport.cgi?bug=37945.
