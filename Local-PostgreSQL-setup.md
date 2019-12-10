# OS X
Assumes [homebrew](https://brew.sh/) is installed

```bash
brew install postgresql
brew services start postgresl
initdb /usr/local/var/postgres -E utf8
createuser -s -r postgres
```