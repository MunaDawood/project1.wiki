# Table of content

1. [Introduction](#Introduction)
2. [Actors/ Roles](#Actors/-Roles)
3. [Context Diagram](#Context-Diagram)
4. [Use case Diagram](#Use-case-Diagram)
5. [Use case description](#Use-case-description)
6. [Functional Requirements](#Functional-Requirements)
7. [Quality Attributes](#Quality-Attributes)
8. [Constraints](#Constraints)
8. [Assumptions ](#Assumptions )


# Introduction 

Having a Online Bookstore is an important thing for authors so they can publish there own books and attract the people that have interest in reading books, the main propose is to make the customers time more valuable so rather than going to the bookstore they can open the website any time they want and browse, borrow or buy any book at any time. While carefully organizing the website content and representing the books professionally and interacting with readers to help writers excel in their books. This project design and implement a website using WordPress.

# Actors/ Roles
* Author: A book writer that writes and publishes his books.
* Customer: A person that is interested in borrowing or buying books from the website.

# Context Diagram

![](https://github.com/MunaDawood/project1/blob/main/Screenshot%202024-04-04%20210845.png)

# Use case Diagram

![](https://github.com/MunaDawood/project1/blob/main/Usecase2.png)

# Use case description

| Actor | - Customer: An individual who wants to purchase books online.     - Author: An individual who writes and publishes books. |
|------------|-------------------------------------------------------------------------------------------------------------------|
| **Preconditions** | - The customer has internet access.                                   - The customer has registered an account on the online book store platform. |
| **Basic Flow** | **1. **Browsing:****   - The customer logs into the online bookstore platform.   - They browse through various categories such as fiction, non-fiction, genres, authors, etc.   - They can search for specific books using the search bar.    **2. **Book Selection:****   - Upon finding a book of interest, the customer clicks on it to view detailed information.   - They can read the book description, view the author's biography, check reviews, and see the price.   - If satisfied, they add the book to their shopping cart. **3. **Shopping Cart:****   - The customer reviews the items in their shopping cart.   - They can modify the quantity or remove items if needed.   - They can choose whether they want to buy the book or just borrow it.   - If they want to borrow the book, they must choose whether they want it delivered to their home and pay, or whether they want to borrow it on the site without paying anything.   - Once satisfied, they proceed to checkout. **4. **Checkout:****   - The customer enters their shipping address and selects a preferred shipping method.   - They choose a payment method (credit/debit card, PayPal, etc.) and enter the necessary payment details.   - They review the order summary, including the total cost with shipping charges and taxes.**5. **Order Confirmation:****   - After confirming the order, the customer receives an order confirmation email with details such as order number, items purchased, total cost, and estimated delivery date. |
| **Alternate Flows** | **Out of Stock Item:** If an item is out of stock, the customer may choose to receive a notification when it becomes available again. They may also explore similar items or choose to back-order if available. - **Payment Failure:** If the payment fails, the customer receives a notification and is prompted to try a different payment method or contact customer support for assistance. - **Address Confirmation:** If the customer's shipping address is incomplete or invalid, they are prompted to correct it before proceeding to checkout. |
| **Postconditions** | - The customer's order is successfully placed and is being processed for shipping. - The customer can track their order status through their account on the online bookstore platform. - The customer can leave reviews and ratings for the purchased books after reading them. |
| **Exceptional Conditions** | - **Server Downtime or Technical Issues:** In case of server downtime or technical issues, the customer may not be able to access the website or complete their purchase. - **Incorrect Book Delivery:** If the customer receives the wrong book or a damaged item, they can request a refund or replacement through customer support. - **Security Breaches:** The online bookstore platform should have robust security measures in place to protect customer data and transactions from unauthorized access or breaches. |
| **Business Benefits** | - **Increased Accessibility:** Customers can conveniently purchase books from anywhere with internet access. - **Expanded Reach:** The online platform allows the bookstore to reach a broader audience beyond its physical location. - **Enhanced Customer Experience:** Features such as personalized recommendations, easy browsing, and secure payment options improve customer satisfaction and retention. - **Data-driven Insights:** The platform collects data on customer preferences, purchasing behavior, and trends, enabling the bookstore to optimize inventory, marketing strategies, and user experience. |


# Functional Requirements 

1. The website shall allow registered user to log in to their account.
1. The website shall allow a non-registered user to create an account.
1. The website shall have a search button for users to search books by author, title or price.
1. The website shall have a clear and good design for showing books clearly.
1. The website shall have an add to shopping cart option for customers to add books they want to purchase.
1. The website shall allow the customer to purchase books that are in their shopping cart.
1. The website shall provide secure paying options.
1. The website shall view the shipping status of orders they have placed.
1. The website shall allow the customer to view ways of contacting the store.
1. The website shall provide a reviews section to the costumers to give their feedback.

# Quality Attributes 

1. The website shall have an intuitive navigation for easy exploration of the portfolio and related content.
1. The website shall have a clear and concise presentation of information for potential clients.
1. System login/logout shall take less than 5 seconds
1. The system shall run properly on all browsers.
1. The system should be light and run smoothly.
1. The order shall be confirmed in order for the payment to be completed
1. Customers must log in to be able to purchase or borrow books authors shall log in to be able to publish books
1. The system shall use a secure connection to connect with the credit/debit card processing system

# Constraints

1. Able to support PC ,android ,mac and all web browsers.
1. Costs for the website development should be in a specific budget.
1. Development must comply with the constrains of the WordPress platform.
1. Have compatibility with existing WordPress themes.

# Assumptions 

1. customers prefer the convenience of online shopping over traditional brick-and-mortar stores
1. customers are willing to pay shipping costs for physical books
1. there is demand for digital book formats
1. effective marketing strategies will drive traffic to the online store and that there is a reliable supply chain for book inventory.