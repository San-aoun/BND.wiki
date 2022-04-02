### Introduction
As a customer, I want to be able to filter my movements for my SavingsRetirment products in MyBND.
Right now we have a movement overview that displays everything, every time. Showing all movements in the movement overview all the time can hurt performance thus customers experience too much.


### Item in Scope
* SQL Server
* Automation test / Regression test
* Web browsers

### Testing Strategy
1. Test with Authorize user
* Ensure the user have product type "SavingsRetirment products" in MyBND
> **Valid Case**
> > 1. The user Authorized can open and go to the page "SavingsRetirment products" in MyBND

> **Invalid Case**
> > 1. The user unauthorized cannot go to the page should a response 403 forbidden and display an error notification on the display

2. Test filter these types of movements 
* Ensure the user is able to filter these types of movements (transactions)
> **Valid Case**
> > 1. The user can filter the Movement type with the status "Incoming" 
> > 2. The user can filter the Movement type with the status "Outgoing"
> > 3. The user can filter the Movement type with the status "FiscalTransfer"
> > 4. If the user receives details from a third party, the user can filter the Movement type with the status "Tax","Fee","Interest" and double-check that the details are correctly mapped.

> **Invalid Case**
> > 1. The user can filter the Movement type while the status "Interest", "Fee", or "Tax" is selected. If there is no response from the third party, the status should not be displayed on the screen and show HTTP response Error.

3. Test filter these types of movements details
* Ensure that all of the data is correct. (pageNumber, pageSize, account, movementType, amount, accountFrom, accountTo)

4. Test sync Data from 3-party
* Ensure that data sync is kept up to date and that information is received correctly.

### Concern / Opinion
- Is it possible to sync data to a third party in real-time, and how long does it take to update the data?
- How to Sync Data Detail from 3-party
