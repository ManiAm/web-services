# REST API Client

A REST API client is any program, tool, or library that sends HTTP requests to a RESTful API and processes the responses. Common types include:

- **Command-line tools** — `curl`, `httpie`
- **Graphical API clients** — Postman, Insomnia, Hoppscotch, ReqBin
- **Programming libraries and built-in APIs** — Python (`requests`, `httpx`, `aiohttp`), JavaScript (`fetch`, `axios`), Java (`HttpClient`)

These clients provide mechanisms for constructing HTTP requests, supplying authentication credentials, and processing responses.

## Public APIs

The [Public APIs](https://github.com/public-apis/public-apis) GitHub repository is a community-maintained list of free, publicly available APIs categorized by domain — finance, health, weather, entertainment, and more. It is a useful resource for learning, prototyping, and testing REST API clients.

## Example

The following examples use a public REST API provided by [disease.sh](https://disease.sh/), which provides disease-related statistics including historical COVID-19 data. The API does not require authentication. Note that some underlying COVID-19 data sources are no longer actively updated, so the returned statistics may not reflect current conditions.

The API documentation is available at:

https://disease.sh/docs/

### Using curl

To get COVID-19 data for the state of California:

```bash
curl https://disease.sh/v3/covid-19/states/california
```

With query parameters (quotes prevent the shell from interpreting `&`):

```bash
curl "https://disease.sh/v3/covid-19/states/california?yesterday=false&allowNull=true"
```

Sample JSON response:

```json
{
    "state": "California",
    "updated": 1731952471064,
    "cases": 12711918,
    "todayCases": 0,
    "deaths": 112443,
    "todayDeaths": 0,
    "recovered": 0,
    "active": 19992,
    "casesPerOneMillion": 321721,
    "deathsPerOneMillion": 2846,
    "tests": 202799362,
    "testsPerOneMillion": 5132573,
    "population": 39512223
}
```

### Using Python

The Python `requests` library is one of the most widely used libraries for making HTTP requests in Python:

```bash
pip install requests
```

The following script wraps the disease.sh API in a reusable client class:

```python
import os
import sys
import json
import logging
import requests

logging.basicConfig(level=logging.INFO, format="%(message)s")
log = logging.getLogger(__name__)

class REST_API_Client():

    def __init__(self, url, api_ver=None, base=None):

        if not REST_API_Client.__with_http_prefix(url):
            raise ValueError(f"Invalid URL: {url}")

        self.baseurl = url.rstrip("/")

        if api_ver:
            self.baseurl += f'/{api_ver}'

        if base:
            self.baseurl += f'/{base}'

        self.headers = {
            'Accept': 'application/json',
        }

        access_token = os.getenv('API_TOKEN', None)
        if access_token:
            self.headers['Authorization'] = f'Bearer {access_token}'


    def get_state_stats(self, state, yesterday=False, allow_null=False):

        url = f"{self.baseurl}/states/{state.lower()}"

        params = {
            "yesterday": "true" if yesterday else "false",
            "allowNull": "true" if allow_null else "false"
        }

        status, output = self.__request("GET", url, params=params)
        if not status:
            return False, output

        return True, output


    ##############################
    ####### Helper Methods #######
    ##############################

    @staticmethod
    def __with_http_prefix(url):

        if url.startswith("http://"):
            return True

        if url.startswith("https://"):
            return True

        return False


    def __request(self, method, url, timeout=10, verify=True, stream=False, **kwargs):

        try:
            response = requests.request(method,
                                        url,
                                        headers=self.headers,
                                        timeout=timeout,
                                        verify=verify,
                                        stream=stream,
                                        **kwargs)
        except requests.exceptions.RequestException as exc:
            return False, str(exc)

        try:
            response.raise_for_status()
        except requests.exceptions.HTTPError as exc:
            return False, f'Return code={response.status_code}, {exc}\n{response.text}'

        if stream:
            return True, response

        if not response.content:
            return True, None

        try:
            data = response.json()
        except requests.exceptions.JSONDecodeError as exc:
            return False, f'Error while decoding content: {exc}'

        return True, data


if __name__ == "__main__":

    rest_obj = REST_API_Client(url="https://disease.sh", api_ver="v3", base="covid-19")

    status, output = rest_obj.get_state_stats("california")
    if not status:
        log.error(output)
        sys.exit(2)

    pretty_out = json.dumps(output, indent=4)
    log.info(pretty_out)
```

---

[← Previous: API Endpoint Design](05_api_endpoint_design.md) | [Next: REST API Server →](07_rest_server.md)
