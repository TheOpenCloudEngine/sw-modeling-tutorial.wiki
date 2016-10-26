# Separating Domain Code and Implementation Code


```

```
## Way 1
Separation by abstract class
```
package com.abc.insurance;

import org.orm.PersistentTransaction;

public abstract class TransactionalBlock {

    public abstract void logic() throws Exception;

    public void run() throws Exception{
        PersistentTransaction t = AutoinsurancePersistentManager.instance().getSession().beginTransaction();
        try {

            logic();

            t.commit();
        }
        catch (Exception e) {
            e.printStackTrace();
            t.rollback();
        }

    }
}

```
business code will be changed like follows:
```
	public void createTestData() throws Exception {

        new TransactionalBlock(){
            @Override
            public void logic() throws Exception{
                Customer customer = new Customer();
                customer.setFirstName("jjy");

                Vehicle vehicle = new Vehicle();
                vehicle.setVid("a");

                Set<Vehicle> vehicles = new HashSet<Vehicle>();
                vehicles.add(vehicle);
                vehicle.setOwner(customer);

                customer.setVehicles(vehicles);

                AutoinsurancePersistentManager.instance().getSession().save(customer);
            }
        }.run();
		
	}
	
```

## Way 2: Using AOP
declare Annotations and Advices
```
package framework;

  ...
@Retention(RetentionPolicy.RUNTIME)
public @interface NeedTransaction {
}
```
```
package framework;

...
@Aspect
@Component
public class TransactionAdvice {

    @Before("@annotation(framework.NeedTransaction)")
    public void initiateTransaction() throws PersistentException {
        System.out.println("start tx");
        AutoinsurancePersistentManager.instance().getSession().beginTransaction();
    }

    @AfterReturning("@annotation(framework.NeedTransaction)")
    public void commitTransaction() throws Exception {
        System.out.println("commit");
        AutoinsurancePersistentManager.instance().getSession().getTransaction().commit();
    }

    @AfterThrowing("@annotation(framework.NeedTransaction)")
    public void rollbackTransaction() throws Exception {
        System.out.println("rollback");
        AutoinsurancePersistentManager.instance().getSession().getTransaction().rollback();
    }
}
```
business code will be changed like follows:
```
@Component
public class NameAndAddressTab {
….
@ServiceMethod(callByContent=true)
@NeedTransaction
public VehiclesTab startMyQoute() throws org.orm.PersistentException {
    getPolicyholder().save();
    VehiclesTab vehiclesTab = new VehiclesTab();
    vehiclesTab.setPolicyholder(getPolicyholder());
    return vehiclesTab;
}
```
