# How To Scrape Google Jobs

[![Oxylabs promo code](https://github.com/oxylabs/how-to-scrape-google-jobs/blob/main/24-Google-Scraper-API.png)](https://oxylabs.io/products/web-api/scrape/serp/google?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

In this two-part tutorial, we're going to show how to scrape Google Jobs data. First, we'll show how to do it for free but if you need data at scale, please refer to the second part of the tutorial. There, we'll demonstrate how to gather large-scale data with Oxylabs API. 

  * [Free Google Jobs Scraper](#free-google-jobs-scraper)
    + [Prerequisites](#prerequisites)
    + [Installation](#installation)
    + [Scraping Google Jobs](#scraping-google-jobs)
    + [Notes](#notes)
  * [Scraping Google Jobs with Oxylabs API](#scraping-google-jobs-with-oxylabs-api)
  * [Google Jobs website overview](#google-jobs-website-overview)
  * [1. Get API access and send a request](#1-get-api-access-and-send-a-request)
    + [Install Python](#install-python)
    + [Send a request for testing](#send-a-request-for-testing)
  * [2. Install and import libraries](#2-install-and-import-libraries)
  * [3. Add your API user credentials](#3-add-your-api-user-credentials)
  * [4. Set up queries and locations](#4-set-up-queries-and-locations)
    + [URL parameters](#url-parameters)
    + [Locations](#locations)
  * [5. Prepare the API payload with parsing instructions](#5-prepare-the-api-payload-with-parsing-instructions)
    + [Job title](#job-title)
    + [Company name](#company-name)
    + [Location](#location)
    + [Date](#date)
    + [Salary](#salary)
    + [Job posted via](#job-posted-via)
    + [URL](#url)
  * [6. Define functions](#6-define-functions)
    + [Submit job](#submit-job)
    + [Check job status](#check-job-status)
    + [Get job results](#get-job-results)
    + [Save data to a CSV file](#save-data-to-a-csv-file)
    + [Scrape Google Jobs](#scrape-google-jobs)
  * [7. Create the main() function](#7-create-the-main-function)
  * [8. Run the complete code](#8-run-the-complete-code)
  * [Practical use cases](#practical-use-cases)
  * [Why choose Oxylabs?](#why-choose-oxylabs)
  * [FAQ](#faq)
  * [Learn more](#learn-more)
  * [Contacts](#contacts)

## Free Google Jobs Scraper

A free tool used to get data about jobs from Google Jobs for a provided search query.

### Prerequisites

To run this tool, you need to have Python 3.11 installed in your system.

### Installation

Open up a terminal window, navigate to this repository and run this command:

```make install```

### Scraping Google Jobs

To scrape jobs from Google Jobs, simply run this command in your terminal with a search query for a job that you need data for:

```make scrape QUERY="<job_query>"```

For this example, let's try scraping for designer jobs. The command should look something like this:

```make scrape QUERY="designer"```

Make sure to enclose your query in quotation marks, otherwise the tool might have trouble parsing it.

After running the command, your terminal should look something like this:

<img width="701" alt="image" src="https://github.com/user-attachments/assets/7958807d-c30b-44fc-bb0a-cd3140ceb7d8">

After the tool has finished running, you should see a file named `jobs.csv` in your current directory.

The CSV file contains available jobs in your area for the position you entered in the query. 
The jobs are listed with these attributes:

- `title` - The title of position.
- `company` - The name of the company.
- `location` - The location of the position.
- `url` - The URL of the Google Jobs page for that job.

Here's an example of how the data can look like:

<img width="854" alt="image" src="https://github.com/user-attachments/assets/cfdb3e6e-c57f-46ba-943c-6f58c0e8e9c2">

### Notes

In case the code doesn't work or your project is of bigger scale, please refer to the second part of the tutorial. There, we showcase how to scrape public data with Oxylabs API.

## Scraping Google Jobs with Oxylabs API

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877) instead.

## Google Jobs website overview

Once you visit the Google Jobs page, you'll see that all job listings for a query are displayed on the left side. Looking at the HTML structure, you can see that each listing is enclosed in the ```<li>``` tag and collectively wrapped within the ```<ul>``` tag:

In this guide, let’s scrape Google Jobs results asynchronously and extract the following publicly available data:

1. Job title
2. Company name
3. Job location
4. Job posted via *[platform]*
5. Job listing date
6. Salary

If you want to extract even more public data, such as job highlights, job description, and similar jobs, expand the code shown in this article to make additional API calls to the scraped job URLs.

### 1. Get API access and send a request
Visit the Oxylabs dashboard and create an account to get access to Google Jobs API, part of the Oxylabs Web Scraper API. It’s equipped with proxy servers, Custom Browser Instructions, Custom Parser, and other advanced features that’ll help you overcome blocks and fingerprinting. See this short guide that shows how to navigate the dashboard. To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

### Install Python
If you don’t have Python installed yet, you can download it from the official Python website. This tutorial is written with Python 3.12.0, so ensure that you have a compatible version.

### Send a request for testing
After creating an API user, copy and save your API user credentials, which you’ll use for authentication. Next, open your terminal and install the requests library:

```bash
pip install requests
```

Then run the following code that scrapes Google Jobs results and retrieves the entire HTML file:

```python
import requests

payload = {
    "source": "google",
    "url": "https://www.google.com/search?q=developer&ibp=htl;jobs&hl=en&gl=us",
    "render": "html"
}

response = requests.post(
    "https://realtime.oxylabs.io/v1/queries",
    auth=("USERNAME", "PASSWORD"),	# Replace with your API user credentials
    json=payload
)
print(response.json())
print(response.status_code)
```

Once it finishes running, you should see a JSON response with HTML results and a status code of your request. If everything works correctly, the status code should be ```200```.

## 2. Install and import libraries

For this project, let’s use the ```asyncio``` and ```aiohttp``` libraries to make asynchronous requests to the API. Additionally, the ```json``` and ```pandas``` libraries will help you deal with JSON and CSV files. 

Open your terminal and run the following command to install the necessary libraries:

```bash
pip install asyncio aiohttp pandas
```

Then, import them into your Python file:

```python
import asyncio, aiohttp, json, pandas as pd
from aiohttp import ClientSession, BasicAuth
```

## 3. Add your API user credentials

Create the API user ```credentials``` variable and use ```BasicAuth```, as ```aiohttp``` requires this for authentication:

```python
credentials = BasicAuth("USERNAME", "PASSWORD") # Replace with your API user credentials
```

## 4. Set up queries and locations

You can easily form Google Jobs URLs for different queries by manipulating the q= parameter:

```
https://www.google.com/search?q=developer&ibp=htl;jobs&hl=en&gl=us
```

This enables you to scrape job listings for as many search queries as you want. 

**Note** that the ```q=```, ```ibp=htl;jobs```, ```hl=```, and ```gl=``` parameters are mandatory for the URL to work.

Additionally, you could set the UULE parameter for geo-location targeting yourself, but that’s unnecessary since the ```geo_location``` parameter of Google Jobs Scraper API does that by default.

### URL parameters

Create the URL_parameters list to store your search queries:

```python
URL_parameters = ["developer", "chef", "manager"]
``` 

### Locations

Then, create the ```locations``` dictionary where the key refers to the country, and the value is a list of geo-location parameters. This dictionary will be used to dynamically form the API payload and localize Google Jobs results for the specified location. The two-letter country code will be used to modify the ```gl=``` parameter in the Google Jobs URL:

```python
locations = {
    "US": ["California,United States", "Virginia,United States", "New York,United States"],
    "GB": ["United Kingdom"],
    "DE": ["Germany"]
}
```

Visit our [documentation](https://developers.oxylabs.io/products/web-scraper-api/features/localization/serp-localization?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877) for more details about geo-locations.

## 5. Prepare the API payload with parsing instructions

Google Jobs Scraper API takes web scraping instructions from a ```payload``` dictionary, making it the most important configuration to fine-tune. The ```url``` and ```geo_location``` keys are set to ```None```, as the scraper will pass these values dynamically for each search query and location. The ```"render": "html"``` parameter enables JavaScript rendering and returns the rendered HTML file:

```python
payload = {
    "source": "google",
    "url": None,
    "geo_location": None,
    "user_agent_type": "desktop",
    "render": "html"
}
```

Next, use [Custom Parser](https://developers.oxylabs.io/products/web-scraper-api/features/custom-parser?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877) to define your own parsing logic with ```xPath``` or ```CSS``` selectors and retrieve only the data you need. Remember that you can create as many functions as you want and extract even more data points than shown in this guide. Head to this Google Jobs URL in your browser and open Developer Tools by pressing Ctrl+Shift+I (Windows) or Option + Command + I (macOS). Use Ctrl+F or Command+F to open a search bar and test selector expressions.

As mentioned previously, the job listings are within the <li> tags, which are wrapped with the <ul> tag. 

As there is more than one ```<ul>``` list on the Google Jobs page, you can form an xPath selector by specifying the ```div``` element that contains the targeted list.

```//div[@class='nJXhWc']//ul/li```

You can use this selector to specify the location of all job listings in the HTML file. In the ```payload``` dictionary, set the ```parse``` key to ```True``` and create the ```parsing_instructions``` parameter with the jobs function:

```python
payload = {
    "source": "google",
    "url": None,
    "geo_location": None,
    "user_agent_type": "desktop",
    "render": "html",
    "parse": True,
    "parsing_instructions": {
        "jobs": {
            "_fns": [
                {
                    "_fn": "xpath",
                    "_args": ["//div[@class='nJXhWc']//ul/li"]
                }
            ],
        }
    }
}
```

Next, create the ```_items``` iterator that will loop over the jobs list and extract details for each listing:

```python
payload = {
    "source": "google",
    "url": None,
    "geo_location": None,
    "user_agent_type": "desktop",
    "render": "html",
    "parse": True,
    "parsing_instructions": {
        "jobs": {
            "_fns": [
                {
                    "_fn": "xpath", # You can use CSS or xPath
                    "_args": ["//div[@class='nJXhWc']//ul/li"]
                }
            ],
            "_items": {
                "data_point_1": {
                    "_fns": [
                        {
                            "_fn": "selector_type",  # You can use CSS or xPath
                            "_args": ["selector"]
                        }
                    ]
                },
                "data_point_2": {
                    "_fns": [
                        {
                            "_fn": "selector_type",
                            "_args": ["selector"]
                        }
                    ]
                },
            }
        }
    }
}
```

For each data point, you can create a separate function within the ```_items``` iterator. Let’s see how ```xPath``` selectors should look like for each Google Jobs data point:

### Job title

```
.//div[@class='BjJfJf PUpOsf']/text()
```

### Company name

```
.//div[@class='vNEEBe']/text()
```

### Location

```
.//div[@class='Qk80Jf'][1]/text()
```

### Date


```
.//div[@class='PuiEXc']//span[@class='LL4CDc' and contains(@aria-label, 'Posted')]/span/text()
```

### Salary

```
.//div[@class='PuiEXc']//div[@class='I2Cbhb bSuYSc']//span[@aria-hidden='true']/text()
```

### Job posted via

```
.//div[@class='Qk80Jf'][2]/text()
```

### URL

```
.//div[@data-share-url]/@data-share-url
```

**Please be aware** that you can only access this job listing URL in your browser with an IP address from the same country used during web scraping. If you’ve used a United States proxy, make sure to use a US IP address in your browser.

In the end, you should have a ```payload``` that looks like shown below. Save it to a separate JSON file and ensure that the ```None``` and ```True``` parameter values are converted to respective JSON values: ```null``` and ```true```:

```python
import json

payload = {
    "source": "google",
    "url": None,
    "geo_location": None,
    "user_agent_type": "desktop",
    "render": "html",
    "parse": True,
    "parsing_instructions": {
        "jobs": {
            "_fns": [
                {
                    "_fn": "xpath",
                    "_args": ["//div[@class='nJXhWc']//ul/li"]
                }
            ],
            "_items": {
                "job_title": {
                    "_fns": [
                        {
                            "_fn": "xpath_one",
                            "_args": [".//div[@class='BjJfJf PUpOsf']/text()"]
                        }
                    ]
                },
                "company_name": {
                    "_fns": [
                        {
                            "_fn": "xpath_one",
                            "_args": [".//div[@class='vNEEBe']/text()"]
                        }
                    ]
                },
                "location": {
                    "_fns": [
                        {
                            "_fn": "xpath_one",
                            "_args": [".//div[@class='Qk80Jf'][1]/text()"]
                        }
                    ]
                },
                "date": {
                    "_fns": [
                        {
                            "_fn": "xpath_one",
                            "_args": [".//div[@class='PuiEXc']//span[@class='LL4CDc' and contains(@aria-label, 'Posted')]/span/text()"]
                        }
                    ]
                },
                "salary": {
                    "_fns": [
                        {
                            "_fn": "xpath_one",
                            "_args": [".//div[@class='PuiEXc']//div[@class='I2Cbhb bSuYSc']//span[@aria-hidden='true']/text()"]
                        }
                    ]
                },
                "posted_via": {
                    "_fns": [
                        {
                            "_fn": "xpath_one",
                            "_args": [".//div[@class='Qk80Jf'][2]/text()"]
                        }
                    ]
                },
                "URL": {
                    "_fns": [
                        {
                            "_fn": "xpath_one",
                            "_args": [".//div[@data-share-url]/@data-share-url"]
                        }
                    ]
                }
            }
        }
    }
}

with open("payload.json", "w") as f:
    json.dump(payload, f, indent=4)
```

This allows you to import the payload and make the scraper code much shorter:

```python
payload = {}
with open("payload.json", "r") as f:
    payload = json.load(f)
```

## 6. Define functions 

There are several ways you can [integrate](https://developers.oxylabs.io/products/web-scraper-api/integration-methods?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877) Oxylabs API, namely Realtime, [Push-Pull](https://developers.oxylabs.io/products/web-scraper-api/integration-methods/push-pull?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877) (supports [batch requests](https://developers.oxylabs.io/products/web-scraper-api/integration-methods/push-pull?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877#batch-query)), and Proxy endpoint. For this guide, let’s use Push-Pull with batch requests, as you won’t have to keep your connection open after submitting a scraping job to the API. The API endpoint to use in this scenario is https://data.oxylabs.io/v1/queries.

You could also use another endpoint to submit batches of up to 5000 URLs or queries. Keep in mind that making this choice will require you to modify the code shown in this tutorial. Read up about batch queries in our documentation.

### Submit job
Define an ```async``` function called ```submit_job``` and pass the ```session: ClientSession``` together with the ```payload``` to submit a web scraping job to the Oxylabs API using the ```POST``` method. This will return the ID number of the submitted job:

```python
async def submit_job(session: ClientSession, payload):
    async with session.post(
        "https://data.oxylabs.io/v1/queries",
        auth=credentials,
        json=payload
    ) as response:
        return (await response.json())["id"]
```

### Check job status

Then, create another ```async``` function that passes the ```job_id``` (this will be defined later) and returns the ```status``` of the scraping job from the response:

```python
async def check_job_status(session: ClientSession, job_id):
    async with session.get(f"https://data.oxylabs.io/v1/queries/{job_id}", auth=credentials) as response:
        return (await response.json())["status"]
```

### Get job results
Next, create an ```async``` function that retrieves the scraped and parsed jobs results. Note that the response is a JSON string that contains the API job details and the scraped content that you can access by parsing nested JSON properties:

```python
async def get_job_results(session: ClientSession, job_id):
    async with session.get(f"https://data.oxylabs.io/v1/queries/{job_id}/results", auth=credentials) as response:
        return (await response.json())["results"][0]["content"]["jobs"]
```
### Save data to a CSV file

Define another ```async``` function that saves the scraped and parsed data to a CSV file. Later on, we’ll create the four parameters that are passed to the function. As the ```pandas``` library is synchronous, you must use ```asyncio.to_thread()``` to run the ```df.to_csv``` asynchronously in a separate thread:

```python
async def save_to_csv(job_id, query, location, results):
    print(f"Saving data for {job_id}")
    data = []
    for job in results:
        data.append({
            "Job title": job["job_title"],
            "Company name": job["company_name"],
            "Location": job["location"],
            "Date": job["date"],
            "Salary": job["salary"],
            "Posted via": job["posted_via"],
            "URL": job["URL"]
        })

    df = pd.DataFrame(data)
    filename = f"{query}_jobs_{location.replace(',', '_').replace(' ', '_')}.csv"
    await asyncio.to_thread(df.to_csv, filename, index=False)
```

### Scrape Google Jobs

Make another ```async``` function that passes parameters to form the Google Jobs ```URL``` and the payload dynamically. Create a variable ```job_id``` and then call the ```submit_job``` function to submit the request to the API and create a ```while True``` loop by calling the ```check_job_status``` function to keep checking whether the API has finished web scraping. At the end, initiate the ```get_job_results``` and ```save_to_csv``` functions:

```python
async def scrape_jobs(session: ClientSession, query, country_code, location):
    URL = f"https://www.google.com/search?q={query}&ibp=htl;jobs&hl=en&gl={country_code}"

    payload["url"] = URL
    payload["geo_location"] = location

    job_id = await submit_job(session, payload)

    await asyncio.sleep(15)

    print(f"Checking status for {job_id}")

    while True:
        status = await check_job_status(session, job_id)
        if status == "done":
            print(f"Job {job_id} done. Retrieving {query} jobs in {location}.")
            break
        elif status == "failed":
            print(f"Job {job_id} encountered an issue. Status: {status}")
            return
        
        await asyncio.sleep(5)

    results = await get_job_results(session, job_id)
    await save_to_csv(job_id, query, location, results)
```

## 7. Create the main() function

You’ve written most of the code, what’s left is to pull everything together by defining an ```async``` function called ```main()``` that creates an ```aiohttp session```. It makes a list of tasks to scrape jobs for each combination of ```location``` and ```query``` and executes each task concurrently using ```asyncio.gather()```:

```python
async def main():
    async with aiohttp.ClientSession() as session:
        tasks = []

        for country_code, location_list in locations.items():
            for location in location_list:
                for query in URL_parameters:
                    task = asyncio.ensure_future(scrape_jobs(session, query, country_code, location))
                    tasks.append(task)

        await asyncio.gather(*tasks)
```

If you run into an SSL certificate verification failure, you can manage SSL by using the ```TCPConnector```:

```python
async def main():
    async with aiohttp.ClientSession(connector=aiohttp.TCPConnector(ssl=False)) as session:
	# Remaining code...
```

Lastly, initialize the event loop and call the ```main()``` function:

```python
if __name__ == "__main__":
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)
    loop.run_until_complete(main())
    print("Completed!")
```
## 8. Run the complete code
Here’s the full Python code that scrapes Google Jobs listings for each query and location asynchronously:

```python
import asyncio, aiohttp, json, pandas as pd
from aiohttp import ClientSession, BasicAuth


credentials = BasicAuth("USERNAME", "PASSWORD") # Replace with your API user credentials

URL_parameters = ["developer", "chef", "manager"]

locations = {
    "US": ["California,United States", "Virginia,United States", "New York,United States"],
    "GB": ["United Kingdom"],
    "DE": ["Germany"]
}

payload = {}
with open("payload.json", "r") as f:
    payload = json.load(f)

async def submit_job(session: ClientSession, payload):
    async with session.post(
        "https://data.oxylabs.io/v1/queries",
        auth=credentials,
        json=payload
    ) as response:
        return (await response.json())["id"]


async def check_job_status(session: ClientSession, job_id):
    async with session.get(f"https://data.oxylabs.io/v1/queries/{job_id}", auth=credentials) as response:
        return (await response.json())["status"]


async def get_job_results(session: ClientSession, job_id):
    async with session.get(f"https://data.oxylabs.io/v1/queries/{job_id}/results", auth=credentials) as response:
        return (await response.json())["results"][0]["content"]["jobs"]


async def save_to_csv(job_id, query, location, results):
    print(f"Saving data for {job_id}")
    data = []
    for job in results:
        data.append({
            "Job title": job["job_title"],
            "Company name": job["company_name"],
            "Location": job["location"],
            "Date": job["date"],
            "Salary": job["salary"],
            "Posted via": job["posted_via"],
            "URL": job["URL"]
        })

    df = pd.DataFrame(data)
    filename = f"{query}_jobs_{location.replace(',', '_').replace(' ', '_')}.csv"
    await asyncio.to_thread(df.to_csv, filename, index=False)


async def scrape_jobs(session: ClientSession, query, country_code, location):
    URL = f"https://www.google.com/search?q={query}&ibp=htl;jobs&hl=en&gl={country_code}"

    payload["url"] = URL
    payload["geo_location"] = location

    job_id = await submit_job(session, payload)

    await asyncio.sleep(15)

    print(f"Checking status for {job_id}")

    while True:
        status = await check_job_status(session, job_id)
        if status == "done":
            print(f"Job {job_id} done. Retrieving {query} jobs in {location}.")
            break
        elif status == "failed":
            print(f"Job {job_id} encountered an issue. Status: {status}")
            return
        
        await asyncio.sleep(5)

    results = await get_job_results(session, job_id)
    await save_to_csv(job_id, query, location, results)


async def main():
    async with aiohttp.ClientSession() as session:
        tasks = []

        for country_code, location_list in locations.items():
            for location in location_list:
                for query in URL_parameters:
                    task = asyncio.ensure_future(scrape_jobs(session, query, country_code, location))
                    tasks.append(task)

        await asyncio.gather(*tasks)


if __name__ == "__main__":
    loop = asyncio.new_event_loop()
    asyncio.set_event_loop(loop)
    loop.run_until_complete(main())
    print("Completed!")
```

After the scraper finishes running, you’ll see all the CSV files saved in your local directory.

Refer to this blog [blog post](https://oxylabs.io/blog/how-to-scrape-google-jobs?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877) for a full guide featuring detailed insights and images.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Labour market research | Which roles are posted, where, and how volume moves month to month |
| Salary benchmarking | Posted salary ranges per title, seniority and location |
| Competitor hiring signals | Which teams a company is growing, and in which offices |
| Recruitment and sourcing | Fresh postings matching a title and location, with the apply link |
| Skills demand tracking | Which tools and technologies appear in requirements over time |
| Job board aggregation | Postings pulled together from the sources Google Jobs indexes |

## Why choose Oxylabs?

- **Any location:** postings as a job seeker in that country or city sees them, with proxies in 195 countries.
- **Built-in proxy management:** a 177M+ rotating proxy pool across 195 countries, so you don't manage IPs yourself.
- **Access handled for you:** CAPTCHA handling, JavaScript rendering and AI-driven fingerprinting are included.
- **Structured output on demand:** results as clean JSON, HTML or Markdown, instead of parsing raw pages yourself.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

## FAQ

### Is it legal to scrape Google Jobs?

Scraping publicly available data is generally allowed, but it depends on your jurisdiction, the data
you collect and how you use it. Job postings often contain personal data about recruiters — avoid
collecting it, respect Google's terms, and get legal advice for your project.

### Why do my Google Jobs results look different from what I see in the browser?

Google Jobs results are personalized by location, language and device. Send the request from the
location you care about and set the language, or results will not match.

### Can I get the original posting URL?

Yes. Each result carries the source and the apply link, so you can follow a posting back to the job
board or company site that published it.

### How do I collect postings for several cities at once?

Run one request per location and merge the results. Requests run in parallel, so a list of cities
takes little longer than a single one.

### How fresh is the data?

Each request fetches the live page, so results are as current as Google Jobs itself. Re-run on a
schedule and compare against what you stored to spot new postings.

## Learn more

- [Oxylabs Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877) — all parameters and request samples.
- [Web API pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877)

Other Google scraping repositories: [Scrape Google Search Results](https://github.com/oxylabs/scrape-google-python), [Google News Scraper](https://github.com/oxylabs/google-news-scraper), [How to Scrape Google Trends](https://github.com/oxylabs/how-to-scrape-google-trends), [How to Scrape Google Scholar](https://github.com/oxylabs/how-to-scrape-google-scholar), [How To Scrape Google Images](https://github.com/oxylabs/how-to-scrape-google-images), [How to Scrape Indeed](https://github.com/oxylabs/how-to-scrape-indeed)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=how-to-scrape-google-jobs&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
