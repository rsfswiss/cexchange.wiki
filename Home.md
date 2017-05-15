# Rest API for euro currency exchange rates.

## Overview

Delivers the exchange rates based on Euro, obtained from ECB:
 [http://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html#dev](http://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html#dev)

The rates are not available only for the previous 90 days (and the current one from around 16:00 CET).
 
The request for a exchange rate must be of the form:

_** http://localhost:8080/eurocurrex/[CUR]/[Date]**_

where [CUR] is the currency code from the ECB website, e.g. USD, JPY,.. 
and [Date] is the date in ISO-8601 format, e.g. 20170131, for example:
 
 http://localhost:8080/eurocurrex/USD/20170511

Will return code 404 (not found) when the information is not available, e.g. the currency code does not exist in ECB, or the date is out of the 90 previous days range.

Will return a 400 (Bad Request) when the date can't be interpreted (is not ISO-8601, YYYYMMDD).
 
Produces JSON format responses and accepts only GET requests.
 
Alternatively you can start from the root resource:

_**http://localhost:8080/eurocurrex**_

to obtain the list of links to available currencies, e.g:

_**http://localhost:8080/eurocurrex/USD**_

and obtain from there all available resources for that currency.

## Running locally 

You will need a local installation of Git and Maven and Internet access. Download this repository to your local machine and execute:

**mvn spring-boot:run **

from the command line at root directory where you downloaded the sources.

This will start the application at localhost:8080/eurocurrex, but you can later change these values at file 'application.properties' if needed.

Test with your browser for example:

_**http://localhost:8080/eurocurrex/JPY/20170503**_
_**http://localhost:8080/eurocurrex/JPY/**_
_http://localhost:8080/eurocurrex/_

you should see Json formatted entries containing the exchange rate values. The json fields are self-descriptive. In case of an exception, also a Json-formatted error message is provided.

## Known limitations, next steps, technical details




