# Table of content 
1. [Introduction](#Introduction)
2. [System Architecture](#System-Architecture)
3. [Design patterns and principles](#Design-patterns-and-principles)
4. [Data Design](#Data-Design)
5. [User Interface Design](#User-Interface-Design)
5. [Use case description](#Use-case-description)
7. [Dependencies](#Dependencies)

# Introduction
* Purpose:
The purpose of online book shopping is to provide consumers (customers)with convenient 24/7 access to a wide selection of books, personalized recommendations, cost savings through discounts and deals, and the ease of home delivery. For sellers (authors), it expands market reach, reduces overhead costs, and offers valuable data insights and marketing opportunities. The publishing industry benefits from increased sales, direct consumer feedback, and more sustainable practices through digital formats. Overall, online book shopping enhances the book-buying experience while supporting business growth and efficiency.
* Scope:
The scope of an online bookstore includes offering a diverse range of books across various genres and formats, such as physical copies, e-books, to a global audience. It encompasses features like user-friendly browsing, personalized recommendations, customer reviews, secure payment processing, and efficient order fulfillment with home delivery.  The scope also covers customer support services and integration with external services like payment gateways and shipping providers to ensure a seamless shopping experience.

# System Architecture
* Overview: An online bookstore is a digital platform offering a wide range of books in various genres and formats, including physical copies, e-books. It provides 24/7 shopping convenience, personalized recommendations, and customer reviews. Key features include secure payment options, user-friendly interfaces, efficient order fulfillment, and home delivery. Digital marketing and data analytics are used to attract and understand customers. Additional services may include pre-orders, exclusive editions, author events, and robust customer support, all aimed at making book purchasing accessible, convenient, and enjoyable.

## Component Diagram
![image](https://github.com/MunaDawood/project1/assets/163287310/fe0fe660-cfbc-4b25-a651-8b0478dceda3)

## Class Diagram
![](https://github.com/MunaDawood/project1/blob/main/SDD_classDiagram.png)

## Sequence Diagram
![image](https://github.com/MunaDawood/project1/assets/163287310/5c33cb30-c5fc-44b0-a426-ce2d4d525dbb)


# Design patterns and principles
* Design Patterns:
1. Model-View-Controller (MVC)
Purpose: Separates the application into three interconnected components, promoting organized code and separation of concerns.

1. Repository Pattern
Purpose: Provides a centralized, consistent way to access data from various sources (e.g., databases, web services).

* Principles:
1. Accessibility:
Make sure the website is responsive and functional.
1. User-Centric Design:
Prioritize user experience by designing intuitive interfaces and navigation structures that make it easy for customers to find and purchase books.
1. Content Quality and Curation:
Curate a diverse and high-quality selection of books to cater to different interests, preferences.

# Data Design
## ERD 
![image](https://github.com/MunaDawood/project1/assets/163287310/19c54e4a-467a-41d3-b3c1-7a778b5fe483)
# User Interface Design

## Wireframe 
![](https://github.com/MunaDawood/project1/blob/main/SDD_wireframe.png)

## User Interface
![](https://github.com/MunaDawood/project1/blob/main/BS1.png)
![](https://github.com/MunaDawood/project1/blob/main/BS2.png)
![](https://github.com/MunaDawood/project1/blob/main/BS3.png)
![](https://github.com/MunaDawood/project1/blob/main/BS4.png)
![](https://github.com/MunaDawood/project1/blob/main/BS5.png)
![](https://github.com/MunaDawood/project1/blob/main/BS6.png)
![](https://github.com/MunaDawood/project1/blob/main/BS9.png)
![](https://github.com/MunaDawood/project1/blob/main/BS8.png)
![](https://github.com/MunaDawood/project1/blob/main/BS7.png)

# Dependencies 
#### External Libraries:
To create an online bookstore, you'll want to utilize a combination of frontend and backend frameworks such as React.js or Vue.js for the frontend, and Node.js with Express.js or Django for the backend. Database libraries like MongoDB or MySQL will handle your data storage needs, while authentication can be managed using libraries like Passport.js or Django REST Framework. For payment processing, Stripe or PayPal integration is common, and image processing can be done with libraries like Sharp (Node.js) or Pillow (Python). Implementing search and filtering features may require Elasticsearch or Algolia, while caching can be managed with Redis. Logging and monitoring can be handled using Winston (Node.js) or Sentry, and messaging queues like RabbitMQ or Kafka can assist with asynchronous tasks. Testing can be done with Jest or Pytest for unit testing and Cypress or Selenium for end-to-end testing, and CDNs like Cloudflare or Akamai can optimize content delivery.
#### Services:
To build an online bookstore, integrate various essential services: use AWS, Google Cloud, or Azure for hosting and storage; purchase domains via GoDaddy or Namecheap and manage DNS with Cloudflare. Handle payments with Stripe or PayPal, and manage user authentication through Auth0 or Firebase. Utilize Amazon RDS or MongoDB Atlas for database needs, and SendGrid for email services. Implement search with Algolia, and use Cloudflare for CDN. Track analytics with Google Analytics, and provide customer support via Zendesk. Manage inventory with TradeGecko, handle shipping with ShipStation, automate marketing with Mailchimp, ensure security with Sucuri, and monitor performance with New Relic.