## Usage

If you point browser to http://localhost:8080 a small utility tool is provided from Spring (called HAL browser). You can start browsing the API by typing in /exchangeRates at the text area.

## Running the API locally 

You will need a local installation of Git, Java, Maven and Internet access. Download this repository (branch 2.0) to your local machine (e.g. 
`git clone -b 2.0 https://github.com/rsfswiss/cexchange.git`
) and execute:

`mvn spring-boot:run`

at the command line from the root `exchange-sample-project` directory, where you downloaded the sources.

This will start the application at localhost:8080, but you can change these values at file 'application.properties' if needed.

## Known limitations

The ECB data is only kept in a very simple in-memory mock backend. By implementing the available interface it can be switched to use a different Spring @Repository. There also interfaces available to add connectors to different financial external sources.

Every time the application starts it will connect to ECB to retrieve the exchange rates information. If this operation fails, the application will not start up (there should be information about the failure in the application logs). There is a configurable cron scheduler expression to determine how often the application should refresh the data from ECB. By default it will do so every working day at 16:05 CET, but frequency should be increased to cover for ECB outages in case this API is made productive in the future.

Searching and browsing the API using the Json links in the responses (Spring built-in HAL specifications) has not been fully reviewed and unit tested, so may need adjustments.

Operations other than GET method should be secured before bringing to production.
