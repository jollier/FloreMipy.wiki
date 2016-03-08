int FindIdLastCustomer();
	void CustomerDaoSave (Customer customer);
	List<CustomerDto> findAllCustomers();
	CustomerDto findCustomerById(int id);
	List<CustomerLightDto> findAllCustomersLight();
	CustomerLightDto findCustomerLightById(int id);