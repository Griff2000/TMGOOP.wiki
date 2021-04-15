```
int selectedCustomerIndex = rentSelectCustomerComboBox.getSelectedIndex();

//Only try to get the customer if a customer has been selected 
if (selectedCustomerIndex > 0) {
    Customer selectedCustomer = customers.get(selectedCustomerIndex);
    //If you wanna get the name (I dunno if that getter exists, just an example)
    string customerName = selectedCustomer.getName();
    
    //Then do some shit with the customer name.. or ID.. or whatever
}
```