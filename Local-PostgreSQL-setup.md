# OS X
Assumes [homebrew](https://brew.sh/) is installed

```bash
brew install postgresql
brew services start postgresl
initdb /usr/local/var/postgres -E utf8
createuser -s -r postgres
```

Once postgres is setup you should be able to run
```bash
bin/rake db:create
```
to initialize the development and test schemas.