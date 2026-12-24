# Shobhit Gupta

**Java Full Stack Developer** · Bengaluru, India · Open to Java backend and full-stack roles

[Portfolio](https://shobhit860.github.io/) · [Résumé (PDF)](https://shobhit860.github.io/Shobhit_Gupta_Full_Stack.pdf?v=20261224) · [LinkedIn](https://www.linkedin.com/in/shobhit-gupta-b40b62205/) · [LeetCode](https://leetcode.com/u/shobhit860/)

At **Capgemini**, I built Spring Boot REST APIs and connected them to React interfaces. I traced production bugs from the browser through Java services to SQL queries and automated UI tests with Selenium and Robot Framework. I started my career at **TCS**.

## [Folio Press](https://github.com/shobhit860/folio-press) · Art print store

I built a searchable storefront with **React, Java 21, Spring Boot and PostgreSQL**. Guests and registered shoppers have separate carts and order histories.

**What happens if a shopper checks out twice?** The server locks the shopper’s record, recalculates the total from catalog prices, saves the order and clears the cart in one transaction. A repeat request finds an empty cart. An integration test verifies that only one order exists.

[Try the cart demo](https://shobhit860.github.io/#projects) · [React storefront](https://github.com/shobhit860/folio-press/blob/main/web/main.jsx#L69-L85) · [Checkout logic](https://github.com/shobhit860/folio-press/blob/main/src/main/java/press/folio/StoreService.java#L59-L70) · [Integration tests](https://github.com/shobhit860/folio-press/blob/main/src/test/java/press/folio/StoreTest.java)

## Currently building

**FulfillX** is a Spring Boot API that compares expected and actual seller payouts. I use Java’s `BigDecimal` to handle differences as small as one paisa and distinguish underpayments, overpayments and exact matches.
