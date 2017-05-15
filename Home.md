# Rest API for euro currency exchange rates.

## Overview

Delivers the exchange rates based on Euro, obtained from ECB:

**_[http://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html#dev](http://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html#dev)_**

The rates are available only for the previous 90 **working** days (and the current day, from around 16:00 CET). Some other dates are not available, corresponding to the _TARGET closing days_, more information can be found at the link above.
 
The request for a exchange rate must be of the form:

_**http://localhost:8080/eurocurrex/[CUR]/[Date]**_

where **[CUR]** is the currency code from the ECB website, e.g. USD, JPY,.. and **[Date]** is the date in **YYYYMMDD** ISO-8601 format, e.g. 20170131, for example:

 _**[http://localhost:8080/eurocurrex/USD/20170511](http://localhost:8080/eurocurrex/USD/20170511)**_

The API will return Json-formatted 404 (Not Found) error when the information is not available, e.g. the currency code does not exist in ECB, or the date is out of the 90 previous days range. Will return a Json-formatted 400 (Bad Request) when the date can't be interpreted (is not ISO-8601, YYYYMMDD). A 500 error in case of any undetermined error.
 
It always produces JSON format responses and accepts only GET requests.
 
Alternatively, you can start from the root resource:

_**[http://localhost:8080/eurocurrex](http://localhost:8080/eurocurrex)**_

to obtain the list of links to available currencies, e.g:

_**[http://localhost:8080/eurocurrex/USD](http://localhost:8080/eurocurrex/USD)**_

and obtain from there all available resources for that currency.

## Running the API locally 

You will need a local installation of Git, Java, Maven and Internet access. Download this repository to your local machine (e.g. `git clone https://github.com/rsfswiss/cexchange.git`) and execute:

`mvn spring-boot:run`

at the command line from the root `exchange-sample-project` directory, where you downloaded the sources.

This will start the application at localhost:8080/eurocurrex, but you can change these values at file 'application.properties' if needed.

Test with your browser, for example:

_**[http://localhost:8080/eurocurrex/JPY/20170503](http://localhost:8080/eurocurrex/JPY/20170503)**_
`{"exchangeRate":"122.47","currencyCode":"JPY","exchangeRateDate":"20170503","_links":{"self":{"href":"http://localhost:8080/eurocurrex/JPY/20170503"}}}`

_**[http://localhost:8080/eurocurrex/USD](http://localhost:8080/eurocurrex/USD)**_
`[{"exchangeRate":"1.0882","currencyCode":"USD","exchangeRateDate":"20170510","links":[{"rel":"USD/20170510","href":"http://localhost:8080/eurocurrex/USD/20170510"}]},{"exchangeRate":"1.086","currencyCode":"USD","exchangeRateDate":"20170511","links":
    ...
    ...
    ...
[{"rel":"USD/20170406","href":"http://localhost:8080/eurocurrex/USD/20170406"}]},{"exchangeRate":"1.063","currencyCode":"USD","exchangeRateDate":"20170407","links":[{"rel":"USD/20170407","href":"http://localhost:8080/eurocurrex/USD/20170407"}]}]`

_**[http://localhost:8080/eurocurrex](http://localhost:8080/eurocurrex)**_
`[{"currencyCode":"USD","links":[{"rel":"USD","href":"http://localhost:8080/eurocurrex/USD"}]},{"currencyCode":"JPY","links":[{"rel":"JPY","href":"http://localhost:8080/eurocurrex/JPY"}]},{"currencyCode":"BGN","links":[{"rel":"BGN","href":"http://localhost:8080/eurocurrex/BGN"}]},{"currencyCode":"CZK","links":[{"rel":"CZK","href":"http://localhost:8080/eurocurrex/CZK"}]},{"currencyCode":"DKK","links":
    ...
    ...
    ...
[{"rel":"THB","href":"http://localhost:8080/eurocurrex/THB"}]},{"currencyCode":"ZAR","links":[{"rel":"ZAR","href":"http://localhost:8080/eurocurrex/ZAR"}]}]`


you should see Json formatted entries containing the exchange rate values. The json fields are self-descriptive. In case of an exception, also a Json-formatted error message is provided.

## Known limitations, next steps, technical details

The ECB data is only kept in a very simple in-memory mock backend. By implementing the available interface it can be switched to use a different Spring @Repository. There also interfaces available to add connectors to different financial external sources.

Every time the application starts it will connect to ECB to retrieve the exchange rates information. If this operation fails, the application will not start up (there should be information about the failure in the application logs).
There is a configurable cron scheduler expression to determine how often the application should refresh the data from ECB. By default it will do so every working day at 16:05 CET, but frequency should be increased to cover for ECB outages in case this API is made productive in the future.

There are hypermedia links included in the Json responses, although these can always be improved, e.g. by adding a next and previous link to the exchange rate results. 

A possible improvement would be to store the ECB information using any open-source, Json-based, in-memory repository, and use spring-data-rest utilities to seamlessly generate the Json responses from the backend annotations.
