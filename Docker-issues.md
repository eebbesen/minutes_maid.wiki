If you get `No space left on device`, try
```bash
docker system prune -a
```

# Running tests
I have periodic issues where running tests or the application in the Docker container fails. For example
* Bundler::GemNotFound: Could not find rake-xxxx in any of the sources

I've found that starting the container and doing a `bundle install` tends to clean these up.
