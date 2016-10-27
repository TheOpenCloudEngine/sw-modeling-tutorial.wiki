## Draw a class diagram for controllers and models

![](https://scontent.xx.fbcdn.net/v/t1.0-9/14523293_10208238828114004_2925621411227841167_n.jpg?oh=08b8edb7ae3c692a57a158745906ce1e&oe=589BA53A)

## My first simple controller
```
package com.abc.insurance.controllers;

import com.abc.insurance.*;
import org.metaworks.annotation.ServiceMethod;

public class NameAndAddressTab {

    Customer model;
        public Customer getModel() {
            return model;
        }
        public void setModel(Customer model) {
            this.model = model;
        }

    public NameAndAddressTab() {
        setModel(new Customer());
	}

	@ServiceMethod(callByContent=true)
	public void startMyQuote() {

        //
        System.out.println("hello "  + getModel().getFirstName());

	}

}
```

rebuild the project and rerun the tomcat
```
\swm\auto-insurance>mvn tomcat7:run-war
```
go to 
```
http://localhost:8090/auto-insurance/runner.html?classname=com.abc.insurance.controllers.NameAndAddressTab
```
 to see the result.

![](https://scontent.xx.fbcdn.net/v/t1.0-9/14725659_10208238859114779_8808034101778936564_n.jpg?oh=9e48ce9ce339bad505852f08a329f01e&oe=58A87851)

## Storing in database
```
	@ServiceMethod(callByContent=true)
	public void startMyQuote() throws Exception {

        //
        System.out.println("hello "  + getModel().getFirstName());

        PersistentTransaction t = com.abc.insurance.AutoinsurancePersistentManager.instance().getSession().beginTransaction();
        try {
            AutoinsurancePersistentManager.instance().getSession().save(getModel());

            t.commit();
        }
        catch (Exception e) {
            t.rollback();

            throw e;
        }
	}
```


