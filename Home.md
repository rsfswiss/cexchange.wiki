# Rest API for euro currency exchange rates.

## Overview

Delivers the exchange rates based on Euro, obtained from ECB:

**_[http://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html#dev](http://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html#dev)_**

The rates are available only for the previous 90 **working** days (and the current day, from around 16:00 CET). Some other dates are not available, corresponding to the _TARGET closing days_, more information can be found at the link above.
 
There are two versions of the API in this GitHub repository:

* **Custom backend**: branch **1.0**, 
see documentation at [https://github.com/rsfswiss/cexchange/wiki/Version-of-the-API-with-custom-backend](https://github.com/rsfswiss/cexchange/wiki/Version-of-the-API-with-custom-backend)
* **JPA backend with spring-data-rest and hal support**:branch **2.0**, 
see see documentation at [https://github.com/rsfswiss/cexchange/wiki/Version-of-the-API-using-spring-data-rest-and-JPA](https://github.com/rsfswiss/cexchange/wiki/Version-of-the-API-using-spring-data-rest-and-JPA)

Master is currently the development version of the spring-data-rest with JPA API.
