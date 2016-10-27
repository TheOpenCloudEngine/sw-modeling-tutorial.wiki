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

you can check the data by querying in mysql workbench:
![](https://scontent.xx.fbcdn.net/t31.0-8/14753315_10208239014558665_5351497046923996308_o.jpg)

## Customize User Interfaces

Adding ejs files for each model classes
### /com/abc/insurance/Customer.ejs
```
<li> name: <%=fields.firstName.here()%>
```

### /com/abc/insurance/controllers/NameAndAddressTab.ejs
```

<ul class="nav nav-tabs">
  <li role="presentation" class="active"><a href="#">Name & Address</a></li>
  <li role="presentation"><a href="#">Vehicles</a></li>
  <li role="presentation"><a href="#">Your Rates</a></li>
</ul>

Provide Policyholder Name & Address

<%=fields.model.here()%>

<%=methods.startMyQuote.here()%>
```

### Adding Bootstrap Styles in runner.html
```
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
	<head>
		<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
		
		<title>Metaworks3 Tester</title>

        <!-- Add here -->

        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap-theme.min.css" integrity="sha384-rHyoN1iRsVXV4nD0JutlnGaslCJuC7uwjduW9SVrLvRYooPp2bWYgmgJQIXwl/Sp" crossorigin="anonymous">
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>
		
```

Result
![](https://scontent.xx.fbcdn.net/v/t1.0-9/14611017_10208238987837997_477739020606359878_n.jpg?oh=ff26fe1a58318df8dd101cfbebbb84ac&oe=58A81330)


