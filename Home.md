# Unalivio's SCF#29 tracker

**Please see a demo video of how the full system works on: https://youtu.be/Z4aFD09G2do**

# Deliverables summary


Our deliverable for SCF29 submission consisted of five deliverables that can be summarized in improving our (MVP) by integrating with additional payment systems for Cash-in, resulting in two extra countries, cards, and a pilot wallet integrations with Beans App. This allows paying users to utilize more legacy systems to make payments for the desired services. 
Additionally, we improved the merchant module, so service providers can verify that a service has been paid on the platform before proceeding to provide it to the end user, by using the merchant Dashboard.
Finally we have been testing different incentive schemes to increase usage on Unalivio.

# **Deliverable 1**

Two additional cash-in countries. We leverage this with our network of Stellar anchors, such as Alfred Pay and more for Brazil/Peru and more LatAm countries

**New country additions**
Starting in October, users can pay in Unalivio using bank wires from Chile, Mexico, Peru and Argentina. (Before we only served Chile and Mexico)

Reviewer Instructions: Reviewer logs into [www.unalivio.com](http://www.unalivio.com/), creates an order and pays directly from their bank with a wire after completing KYC. 

**Result:** Competed 👍. We built the backend and frontend system, KYC program, and all details of UX/UI for making payments.


# **Deliverable 2**

Description:  Increase usage by integrating cards for Cash-in, prioritizing Stellar anchor for increased USDC usage.


Card Cash-in, and integration with Stellar Anchor 
After running surveys and tests, we concluded our users prefer cards for making international payments. We decided to integrate card options for payments.
This included setting up a company in Mexico in order to do this process. Setting up a company consisted on completing legal paperwork with our operation company in Panama, working with legal teams in Mexico and completing different requirements to be 100% compliant with the law

**Result:** Card cash in Completed 👍, Mexican setup 90% ready. We have integrated Stripe as a temporary solution, and are also completing the PMI card integration from Mexico, to migrate all TXs to USDC.
We will migrate all card transactions to PMI after a final review with our banking partner, who required a we made the terms and conditions and other documents be made under specific guidelines. 

Reviewer Instructions: Reviewer creates an order and completes payment with a debit or credit card. After payment user receives immediate confirmation, and checks automation process.
Result: Competed 👍. We built all backend systems and integrated into Stripe and Stellar anchor PMI to trigger order confirmations.

# **Deliverable 3**

Build a merchant order confirmation module.


**Build Merchant backoffice**
Develop admin features requested by merchant users:

Based on feedback from our merchants, we developed a “Sales and confirmation for Employees Hub and module. This module allows store owners to create sub-accounts for employees, enabling them to conveniently and securely verify online transactions and confirm payment histories.

**Result:** Completed 👍 Backend completed and frontend system operational for merchants, Back office has two modules, perform admin tasks: Confirmation, order checks, withdrawals. 
Please see demo on this video


# **Deliverable 4**

Pilot integration with Stellar wallet partner; Integrate into Beans app wallet:

**Result:** Competed 👍 Backend completed and frontend system integrated for payments with Beans app. 
How to validate: Please select and order from this list, and pay from beans app (These are 1.5 USDC donations to a dog shelter! You will be testing, and doing good! 

See the list of orders to test from beans on this link: LINK


# **Deliverable 5**

Incentives program to grow Stellar transactions and volume


Action: Define, iterate, launch and measure a business incentives tool to improve Stellar transactions
Launch and test different incentives schemes to measure and increase Stellar usage activities on partner wallet. Automation will be done at a later stage to develop automated tools to enhance the system for tasks such as processing 


**Result:** Competed 👍 During this time, the Unalivio team tested different schemes to drive users to the Unalivio solution; including but not limited to:
* Discounts
* Cashbacks
* Add gifts on purchase
From all these, the only one that had an impact on transactions was gifting an “extra” good at purchase. 
See testing image here:

![WhatsApp Image 2024-11-14 at 8 29 36 AM](https://github.com/user-attachments/assets/887b422d-22ca-4fcd-b344-c2edeb43458c)
![WhatsApp Image 2024-11-14 at 8 30 19 AM](https://github.com/user-attachments/assets/5b22f710-0f31-4233-8c9b-103735aa474b)
