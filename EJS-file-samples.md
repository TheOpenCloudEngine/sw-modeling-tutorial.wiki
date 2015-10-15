Customer.ejs

`<font color=blue>
           이름: <%=fields.firstName.here()%>
       </font>
`


NameAndAddressTab.ejs

`
<h1>고객기본정보 입력</h1>

<%=fields.model.here()%>

<p>

<%=methods.startMyQuote.here()%>

`