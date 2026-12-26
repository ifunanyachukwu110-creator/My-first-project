SPARKLECARE FACILITY SERVICES

QUOTE ENGINE — README
1. PROJECT OVERVIEW
The SparkleCare Quote Engine is an automated quotation management system built with n8n. It helps SparkleCare Facility Services process customer Requests for Quotation (RFQs), calculate service costs, prepare quotations for management approval, send approved quotations to customers, and follow up on unanswered quotations.
The system consists of three separate workflows:
WF1 — RFQ Intake & Quote Draft
This workflow has two entry points: Gmail and Tally. This means customers can submit their quotation requests either through email or an online form.
The system extracts the client's information, including relevant details from attached requirements documents.
Gemini analyses the submitted information and extracts key details such as the services requested, cleaning frequency, floor area and other relevant requirements.
It then retrieves the company's rate card and uses the pricing information in the Pricing Engine to calculate the cost of the requested services.
After calculating the quotation, the workflow stores the enquiry and its details in Airtable.
An AI Agent then generates a professional quotation, which is sent to the Managing Director through Telegram for approval.
WF2 — Approval & Sending
The Managing Director has three available actions: Send, Edit or Discard the quotation.
When the MD approves the quotation by selecting Send, the system automatically sends it to the client's email address.
If an edit is requested, the quotation goes through the revision process before being sent.
If the quotation is discarded, the system updates the enquiry's status accordingly.
The workflow also records when an approved quotation is sent and creates a calendar reminder for follow-up.
WF3 — Automated Follow-Up
This workflow runs daily at 9:00 a.m. It checks Airtable for quotations that have been sent at least three days earlier and are eligible for follow-up.
The system generates and sends a follow-up email to the customer.
After the second follow-up attempt, it alerts the Managing Director so that further action can be taken.
2. PRICING LOGIC
The Pricing Engine retrieves service rates from the Google Sheets Rate_Card tab and calculation settings from the Config tab. This allows the business to update its prices and pricing settings without changing the workflow code.
The pricing calculation follows these rules:
Number of cleaners: The total cleaning area is divided by 450 square metres. The result is rounded up to determine the number of cleaners required.
Supervision: One supervisor is included when five or more cleaners are required.
Labour cost: The number of cleaners is multiplied by ₦145,000, while each supervisor is charged at ₦210,000.
Consumables: The total cleaning area is multiplied by ₦180.
Service frequency: The base monthly cost is adjusted using the applicable frequency multiplier:
•	Daily: 1.00
•	Three times weekly: 0.65
•	Weekly: 0.35
Additional services: Requested additional services are checked against the services listed on the rate card. Quarterly services are priced according to their specified visit rate, while one-off services are handled separately.
Unlisted services: If a requested service is not on the rate card, it is marked as Needs Manual Pricing rather than being assigned an estimated price.
Contract discount: A 5% discount applies to the recurring subtotal for contracts of at least 12 months. Contracts of at least 24 months receive a 10% discount.
The monthly recurring total is calculated after applying the applicable discount. The annual recurring total is calculated by multiplying the monthly recurring total by 12, while the contract total is calculated using the monthly recurring total and the contract duration.
Additional services billed separately are not included in the recurring total unless specifically incorporated into the quotation.
3. SECTION 08: SCENARIO TESTING
The following are the six scenarios specified in the assignment and how the system is designed to handle them.
Scenario 1: Gemini returns JSON inside code fences
The response needs to be cleaned before it can be used by the next node. The parser removes the Markdown code fences and extracts the JSON content. If the response cannot be parsed, the issue should be flagged for manual review.
Scenario 2: The customer describes a building with multiple floors
For example, if a customer states that a building has three floors with approximately 600 square metres on each floor, the total area should be calculated as 1,800 square metres. This total is then used for the pricing calculation.
Scenario 3: The customer submits a scanned document or photograph
The document is processed to extract the cleaning requirements. If the information cannot be read or confirmed, the enquiry should be sent for manual review rather than being used to calculate an unreliable quotation.
Scenario 4: A customer submits the Tally form without an attachment
The workflow uses the information entered directly into the form. An attachment is not required for the enquiry to continue through the quotation process.
Scenario 5: The MD clicks the Send button more than once
The workflow checks the quotation's current status before processing the approval. Only quotations awaiting approval are allowed to proceed through the sending process. Once the quotation has been sent and its status updated, subsequent approval attempts are prevented from sending it again.
Scenario 6: A customer requests a service that is not on the rate card
The service is identified as Needs Manual Pricing. It is not assigned an invented price, and the Managing Director is informed so that the request can be reviewed before a final price is provided.
4. CONCLUSION
Building this system helped me understand how different tools can work together to handle a business process.
Instead of treating customer enquiries, pricing, quotation approval and follow-ups as separate activities, I connected them through three workflows.
The aim was to reduce the amount of manual work involved in preparing quotations while still allowing management to review and approve every quotation before it is sent to a customer.


