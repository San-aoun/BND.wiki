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
> > 4. The user can filter the Movement type with the status "Interest" in case get detail from 3-Party and check to map correctly details
> > 5. The user can filter the Movement type with the status "Fee" in case get detail from 3-Party and check to map correctly details
> > 6. The user can filter the Movement type with the status "Tax" in case get detail from 3-Party and check to map correctly details

> **Invalid Case**
> > 1. The user can filter the Movement type while status "Interest", "Fee", "Tax" No response from 3-party the status should not show on screen

3. Test filter these types of movements details
* Ensure data details are correct (pageNumber, pageSize, account, movementType, amount, accountFrom, accountTo)

4. Test sync Data from 3-party
* Ensure data sync updated and get information correcly

### Concern / Opinion
- Sync data to 3-party are real-time or not and how long to wait to update the data
- How to sync data detail from 3-party
