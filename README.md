# ⚡ REST API Performance Testing with Apache JMeter

Load test of the [Restful-Booker](https://restful-booker.herokuapp.com) booking API using Apache JMeter: 10 concurrent users running a full booking workflow (80 requests), with response assertions, dynamic value extraction, and an HTML dashboard report.

## 📌 Project Overview

This project measures how a REST API behaves under concurrent load. Each virtual user runs the complete booking lifecycle (create, read, update, partially update, delete) with authentication, while JMeter records response times, throughput and errors per request.

## 🎯 Test Scenario

| Setting | Value |
|---------|-------|
| 👥 Virtual users (threads) | 10 |
| ⏱️ Ramp-up period | 1 second |
| 🔁 Loop count | 1 |
| 📨 Total requests | 80 (10 users × 8 requests) |
| 🌐 Protocol | HTTPS |

**Workflow executed by each user**

| # | Transaction | Method | Endpoint |
|---|-------------|--------|----------|
| 1 | 📋 GetBookingIds | GET | `/booking` |
| 2 | ➕ CreateBooking | POST | `/booking` |
| 3 | 🔍 GetSpecificBooking | GET | `/booking/{bookingid}` |
| 4 | 🔑 CreateToken | POST | `/auth` |
| 5 | ✏️ UpdateBooking | PUT | `/booking/{bookingid}` |
| 6 | 🔍 GetSpecificBooking | GET | `/booking/{bookingid}` |
| 7 | 🩹 PartialUpdateBooking | PATCH | `/booking/{bookingid}` |
| 8 | 🗑️ DeleteBooking | DELETE | `/booking/{bookingid}` |

## ✨ Key Features

- 🔗 **Dynamic correlation:** JSON Extractors capture `bookingid` and `token` from responses and reuse them in later requests.
- 🧾 **HTTP Header Managers:** Content-Type, Accept, and token-based Cookie/Authorization headers.
- ✅ **Response Assertions:** response code and response message are validated on every request.
- 📊 **Multiple listeners:** View Results Tree, Summary Report, Aggregate Report/Graph, Assertion Results, Graph Results, and Results Table.
- 📈 **HTML dashboard:** generated from the `.jtl` results file.

## 📊 Test Execution Summary

| Metric | Result |
|--------|--------|
| Total Samples | 80 |
| Errors | 20 (25.00%) |
| Average Response Time | 741 ms |
| Median Response Time | 369 ms |
| Min / Max Response Time | 230 ms / 5,384 ms |
| 90th / 95th / 99th Percentile | 1,949 ms / 4,329 ms / 5,384 ms |
| Throughput | 9.5 requests/sec |
| Received / Sent | 53.4 KB/sec / 2.7 KB/sec |

### Results by Transaction

| Transaction | Samples | Errors | Avg (ms) | Median (ms) | 90th % (ms) | Max (ms) |
|-------------|---------|--------|----------|-------------|-------------|----------|
| GetBookingIds | 10 | 0 | 3,240 | 2,269 | 5,371 | 5,384 |
| CreateBooking | 10 | 10 (100%) | 401 | 496 | 498 | 498 |
| GetSpecificBooking | 20 | 0 | 400 | 247 | 615 | 1,019 |
| CreateToken | 10 | 10 (100%) | 337 | 250 | 687 | 719 |
| UpdateBooking | 10 | 0 | 559 | 745 | 747 | 747 |
| PartialUpdateBooking | 10 | 0 | 321 | 373 | 376 | 376 |
| DeleteBooking | 10 | 0 | 267 | 235 | 504 | 532 |
| **Total** | **80** | **20 (25%)** | **741** | **369** | **1,949** | **5,384** |

## 🔍 Findings

- ❌ **All 20 errors are the same assertion mismatch:** `CreateBooking` and `CreateToken` return **200 OK**, while the assertions expect **201 Created**. The requests themselves succeeded; the API's actual behaviour differs from the expected status code.
- 🐢 **`GetBookingIds` is the slowest request** (average 3.2 s). It returns the full list of bookings (about 39 KB) and is each user's first request, so it also includes connection setup time.
- ⚡ **All other requests are fast** (average 267–559 ms) even with 10 concurrent users.

## 🛠️ Tools & Technologies

![JMeter](https://img.shields.io/badge/Apache_JMeter-D22128?style=for-the-badge&logo=apachejmeter&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

## 📁 Project Files

- 📄 `Project_2.jmx` – JMeter test plan
- 📈 `Project_2.jtl` – Raw test results
- 📊 `report/index.html` – HTML dashboard report (open in a browser)
- 🧾 `report/statistics.json` – Summary statistics

## ▶️ How to Run

**Prerequisites:** [Java](https://www.java.com) (8 or newer) and [Apache JMeter](https://jmeter.apache.org/download_jmeter.cgi)

1. Open `Project_2.jmx` in JMeter (GUI) to view or edit the test plan.
2. Run it from the command line in non-GUI mode:

```bash
jmeter -n -t Project_2.jmx -l Project_2.jtl -e -o report
```

3. Open `report/index.html` in a browser to see the dashboard.

> Delete any existing `Project_2.jtl` and `report` folder before rerunning, because JMeter will not write into non-empty ones.

## 💡 Key Skills Demonstrated

- Performance / Load Testing of REST APIs
- Test Plan Design (Thread Groups, Controllers, HTTP Samplers)
- Dynamic Value Extraction (JSON Extractor) and Request Correlation
- Response Assertions
- Test Result Analysis (response time, percentiles, throughput, error rate)
- JMeter HTML Dashboard Reporting
- Non-GUI Test Execution

## ⚠️ Note

This test was run for learning purposes against Restful-Booker, a public practice API. Please do not run it at high load against systems you do not own or have permission to test.
