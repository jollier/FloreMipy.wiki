void save(Customer customer);
	
CustomerDto getCustomerByLoginAndPassword(String login, String password);
	
List<CustomerDto> findAllCustomers();