## Exceptions
* `HTTPRequestException` is the most basic exception raised by w3af when one HTTP request fails

* `ScanMustStopException` is raised by the [extended_urllib.py](https://github.com/andresriancho/w3af/blob/master/w3af/core/data/url/extended_urllib.py) when multiple HTTP requests fail in a row, potentially indicating that the remote server is unreachable.

## Key code sections where exceptions are raised

## Key code sections where exceptions are handled
