[Alibaba Suppliers Scraper](https://apify.com/nifty.codes/alibaba-suppliers-scraper?fpr=data)

# Introduction

This actor extracts Suppliers in a List from Alibaba. It captures detailed business profiles, verification statuses, and performance metrics from supplier search result pages. It provides structured data for lead generation and competitor analysis.

# Data Fields

| Field Name | Description | Example |
| --- | --- | --- |
| Company ID | Unique identifier for the supplier | 214589632 |
| Company Name | Legal name of the business | Shenzhen Electronics Co., Ltd. |
| Company Title | Display title of the company | Shenzhen Electronics |
| Company Icon | URL to the company logo | [https://sc01.alicdn.com/icon.png](https://sc01.alicdn.com/icon.png) |
| Company Profile URL | Link to the supplier storefront | [https://example.alibaba.com/company_profile.html](https://example.alibaba.com/company_profile.html) |
| All Company Images | Array of images from the listing | ["[https://img.alicdn.com/1.jpg](https://img.alicdn.com/1.jpg)"] |
| Country Code | Two-letter country code | CN |
| City | City location of the supplier | Shenzhen |
| Gold Years | Formatted string of years on platform | 5 YRS |
| Gold Years Number | Integer value of gold years | 5 |
| Is Factory | Boolean indicating manufacturing status | true |
| Verified Supplier | Boolean for verified status | true |
| Verified Supplier Pro | Boolean for premium verification | false |
| Review Score | Average star rating | 4.8 |
| Review Count | Total number of reviews | 156 |
| Review Link | URL to the reviews page | [https://example.alibaba.com/review.html](https://example.alibaba.com/review.html) |
| On Time Delivery | Percentage of orders delivered on time | 98.5% |
| Reply Average Time | Average response time to inquiries | < 3h |
| Reorder Rate | Percentage of returning customers | 25% |
| Online Revenue | Estimated platform revenue | $100,000+ |
| Contact Supplier URL | Link to the contact form | [https://message.alibaba.com/contact.htm](https://message.alibaba.com/contact.htm) |
| Chat Token | Identifier for the chat system | abc123token |
| TML ID | Technical merchant ID | 987654321 |
| Main Products | List of primary goods sold | ["USB Cables", "Chargers"] |
| Is New Ad | Boolean for advertisement status | false |
| All Icon List | List of platform badges | ["Trade Assurance", "Verified"] |
| Supplier Tags | Descriptive tags for the business | ["OEM", "ODM"] |

# Input

- `urls`: Array of Alibaba supplier search result URL strings.
- `maxItems`: Maximum number of suppliers to extract per URL. Default is 100.

# Example Input

```
{
  "urls": ["https://www.alibaba.com/trade/search?SearchText=electronics&indexArea=company_en"],
  "maxItems": 50
}
```

# Example Output

```
[
  {
    "companyId": "214589632",
    "companyName": "Shenzhen Electronics Co., Ltd.",
    "companyTitle": "Shenzhen Electronics",
    "companyIcon": "https://sc01.alicdn.com/icon.png",
    "companyProfileUrl": "https://example.alibaba.com/company_profile.html",
    "allCompanyImages": ["https://img.alicdn.com/1.jpg"],
    "countryCode": "CN",
    "city": "Shenzhen",
    "goldYears": "5 YRS",
    "goldYearsNumber": 5,
    "isFactory": true,
    "verifiedSupplier": true,
    "verifiedSupplierPro": false,
    "reviewScore": 4.8,
    "reviewCount": 156,
    "reviewLink": "https://example.alibaba.com/review.html",
    "onTimeDelivery": "98.5%",
    "replyAverageTime": "< 3h",
    "reorderRate": "25%",
    "onlineRevenue": "$100,000+",
    "contactSupplierUrl": "https://message.alibaba.com/contact.htm",
    "chatToken": "abc123token",
    "tmlId": "987654321",
    "mainProducts": ["USB Cables", "Chargers"],
    "isNewAd": false,
    "allIconList": ["Trade Assurance", "Verified"],
    "supplierTags": ["OEM", "ODM"]
  },
  {
    "companyId": "335577991",
    "companyName": "Guangzhou Trading Group",
    "companyTitle": "Guangzhou Trading",
    "companyIcon": "https://sc01.alicdn.com/icon2.png",
    "companyProfileUrl": "https://gztrading.alibaba.com/company_profile.html",
    "allCompanyImages": ["https://img.alicdn.com/2.jpg"],
    "countryCode": "CN",
    "city": "Guangzhou",
    "goldYears": "10 YRS",
    "goldYearsNumber": 10,
    "isFactory": false,
    "verifiedSupplier": true,
    "verifiedSupplierPro": true,
    "reviewScore": 4.9,
    "reviewCount": 842,
    "reviewLink": "https://gztrading.alibaba.com/review.html",
    "onTimeDelivery": "100%",
    "replyAverageTime": "< 1h",
    "reorderRate": "40%",
    "onlineRevenue": "$1,000,000+",
    "contactSupplierUrl": "https://message.alibaba.com/contact.htm?id=335577991",
    "chatToken": "xyz789token",
    "tmlId": "123456789",
    "mainProducts": ["Smart Watches", "Headphones"],
    "isNewAd": true,
    "allIconList": ["Trade Assurance", "Verified Pro"],
    "supplierTags": ["Wholesaler", "Exporter"]
  }
]
```

### Want more from Alibaba?

This actor only covers **Suppliers in a List**. The full **Alibaba Scraper** browser extension also includes **Products in a List, Product Details, Reviews in a List, Supplier Details** with unlimited personal use, real-time scraping with your logged-in sessions, CSV/Excel/JSON export, field customization, and scheduled monitoring.

**[Get the Alibaba Scraper extension](https://nifty.codes/e/alibaba-scraper)**

# Disclaimer

This tool extracts publicly available data. Users are responsible for compliance with applicable terms of service.