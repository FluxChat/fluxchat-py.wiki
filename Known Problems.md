# cryptography Package under macOS

Problem:

```bash
$ ./bin/setup.sh
...
  Attempting uninstall: cryptography
    Found existing installation: cryptography None
    Not uninstalling cryptography at /usr/local/lib/python3.13/site-packages, outside environment /Users/thefox/work/dev/fluxchat_py/.venv
    Can't uninstall 'cryptography'. No files were found to uninstall.
```

Solution:

```bash
brew uninstall cryptography
```
