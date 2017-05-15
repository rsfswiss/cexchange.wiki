## Usage

If you point browser to http://localhost:8080 a small utility tool is provided from Spring (called HAL browser). You can start browsing the API by typing in /exchangeRates at the text area.

## Running the API locally 

You will need a local installation of Git, Java, Maven and Internet access. Download this repository to your local machine (e.g. 
`git clone -b 2.0 https://github.com/rsfswiss/cexchange.git`
) and execute:

`mvn spring-boot:run`

at the command line from the root `exchange-sample-project` directory, where you downloaded the sources.

This will start the application at localhost:8080, but you can change these values at file 'application.properties' if needed.

## Known limitations

Searching and browsing the API using the Json links in the responses (Spring built-in HAL specifications) has not been fully reviewed and may need adjustments.

Operations other than GET method should be secured before bringing to production.

