### Introduction
As a customer, I want to be able to filter my movements for my SavingsRetirment products in MyBND.
Right now we have a movement overview that displays everything, every time. Showing all movements in the movement overview all the time can hurt performance thus customers experience too much.


### Item in Scope
* SQL Server
* Automation test / Regression test
* Web browsers

### Testing Strategy
1. Test with Authorize user
* Ensure the user have "SavingsRetirment products" in MyBND
> **Valid Case**
> > 1. The user Authorized can open and go to the page "SavingsRetirment products" in MyBND

> **Invalid Case**
> > 1. The user unauthorized cannot go to the page should a response 403 and display an error notification on the display

2. Test filter these types of movements 

### Concern / Opinion


### Release Criteria