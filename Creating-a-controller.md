## Drawing a class diagram for controllers and models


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