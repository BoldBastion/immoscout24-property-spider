[Immoscout24 Property Spider](https://apify.com/getdataforme/immoscout24-property-spider?fpr=data)

## Introduction

The Immoscout24 Property Spider is a powerful Apify Actor designed to scrape and extract detailed property listings from Immoscout24, Germany's leading real estate platform. It enables users to gather comprehensive data on houses, apartments, plots, and garages for buying or renting, making it an invaluable tool for real estate professionals, investors, and researchers. By automating data collection, this Actor saves time and ensures access to up-to-date market information.

## Features

- **Comprehensive Data Extraction**: Scrapes key details like property type, location, price, and availability from Immoscout24 listings.
- **Flexible Filtering**: Supports targeted searches by location, property type (house, apartment, plot, garage), and transaction type (buy or rent).
- **Customizable Limits**: Allows setting item limits to control the volume of data extracted, optimizing performance and costs.
- **High Reliability**: Built with robust error handling to manage site changes and ensure consistent data quality.
- **Fast and Scalable**: Leverages Apify's cloud infrastructure for quick, parallel processing of large datasets.
- **JSON Output**: Delivers structured, machine-readable data ideal for integration with analytics tools or databases.
- **User-Friendly Interface**: Simple input configuration via Apify's web console, no coding required.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Location | string | No | Specifies the city or region for property searches. | "berlin" |
| PropertyType | string | No | Filters results by property type: house, apartment, plot, or garage. | "apartment" |
| BuyRent | string | No | Chooses between buying or renting properties. | "rent" |
| ItemLimit | integer | No | Limits the number of properties to extract (default: 10). | 50 |

## Example Usage

### Input JSON

```
{
  "Location": "munich",
  "PropertyType": "house",
  "BuyRent": "buy",
  "ItemLimit": 20
}
```

### Output JSON

```
[
  {
    "id": "123456",
    "title": "Beautiful Family House in Munich",
    "location": "Munich, Bavaria",
    "propertyType": "house",
    "transactionType": "buy",
    "price": 500000,
    "area": 150,
    "rooms": 4,
    "description": "Spacious house with garden.",
    "url": "https://www.immoscout24.de/expose/123456"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data for analyzing real estate trends, pricing, and demand in specific locations.
- **Competitive Intelligence**: Monitor competitors' listings to understand market positioning and pricing strategies.
- **Price Monitoring**: Track property prices over time to identify investment opportunities or market fluctuations.
- **Content Aggregation**: Build databases of property listings for real estate websites or apps.
- **Academic Research**: Collect data for studies on housing markets, urban development, or economic indicators.
- **Business Automation**: Automate lead generation for real estate agents by extracting contact details and property specs.

## Installation and Usage

1. Search for "Immoscout24 Property Spider" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The Actor outputs data in JSON format, with each item representing a property listing. Key fields include:

- `id`: Unique identifier for the listing.
- `title`: Property title.
- `location`: Geographic details.
- `propertyType`: Type of property (e.g., house, apartment).
- `transactionType`: Buy or rent.
- `price`: Listed price.
- `area`: Size in square meters.
- `rooms`: Number of rooms.
- `description`: Brief property description.
- `url`: Link to the full listing.

This structured format ensures easy parsing and integration with other tools.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!