## Exceptions
 * Sub-classes of `urllib2.URLError` are raised by w3af when **one HTTP request** fails

 * `HTTPRequestException` is raised by w3af when **one HTTP request** fails

 * `ScanMustStopException` is raised by the [extended_urllib.py](https://github.com/andresriancho/w3af/blob/master/w3af/core/data/url/extended_urllib.py) when **multiple HTTP requests fail** in a row, potentially indicating that the remote server is unreachable.

 * `ScanMustStopByUserRequest` is a subclass of `ScanMustStopException` which is raised when we want to stop the scan. This exception is raised by the [extended_urllib.py](https://github.com/andresriancho/w3af/blob/master/w3af/core/data/url/extended_urllib.py) only when the user clicks "stop" in the UI.

## Key code sections where exceptions are raised

## Key code sections where exceptions are handled
