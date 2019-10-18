
# Sequence diagram
## Partial escrow
[View](https://drive.google.com/file/d/1p6qs65asrLLjCzuKCQXpQ9uLvls3RzMI/view)

Loop over offers until the Requester accepts one

## Full escrow
The same as the partial escrow except that is is the platform that the sender sends the sum to the platform, and will in turn send it to the requester

# Class diagram
## Physical description
**User** (firstname, lastname, birthdate, address, email, phonenumber, bankaccount, idcard/passport, picture, username, password, datetime)

**BankAccount** (user, label, country, currency, bankName, iban/rib, swift, datetime)

**Ad** (title, description, amount, acceptedPaymentMethods, datetime)

**Offer** (description, exchangerate, equivalentAmount, paymentMethod, datetime)

**Message** (text, from, to, datetime)

## Diagram
TODO