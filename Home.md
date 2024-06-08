## Troubleshooting
For the times when `parinfer-rust-mode` needs your guidance.

### Guile Support

If guile is your flavour of scheme you can override the scheme option in the `parinfer-rust-major-mode-options` `plist` with `parinfer-rust-guile-options`.

```emacs-lisp
(setopt parinfer-rust-major-mode-options (plist-put parinfer-rust-major-mode-options 'scheme-mode 'parinfer-rust-guile-options))
```

### Vundo
If you use `vundo` you might occasionally get an error message like:
```emacs-lisp
Error running timer ‘track-changes--call-signal’: (buffer-read-only #<buffer parinfer-rust-mode.el>)
```

This is caused by `vundo` locking the buffer as read-only while you are going through the `undo-tree`. The fix here would be to use vundo's hooks to turn parinfer-rust-mode off and on as necessary.
```emacs-lisp
(use-package parinfer-rust-mode
 ;; ...
 :config
 (add-hook 'vundo-pre-enter-hook (lambda () (parinfer-rust-mode 0) nil t))
 (add-hook 'vundo-post-exit-hook (lambda () (parinfer-rust-mode 1) nil t)))
```