The TestSuite contains 2 Test cases.

### DocumentRepository-IHE-ProvideAndRegister

The SUT is the DocumentRepository. We use the NIST repository available here: http://ihexds.nist.gov:12090/tf6/services/xdsrepositoryb?wsdl. It can be configured in GITB with the following values:

Parameter | Value
------------ | -------------
network.host | ihexds.nist.gov
network.port | 12090
http.uri | tf6/services/xdsrepositoryb

### DocumentSource-IHE-ProvideAndRegister

The SUT is the DocumentSource, so, you'll need a client that can send a SOAP request with attachments to the simulated DocumentRepository.

For example, by using the following command:

`curl -v --header 'Content-Type: multipart/related; type="application/xop+xml"; start-info="application/soap+xml"; start="<root>"; boundary="----=_Part_0_1438842057.1436359176644";" --data-binary @http_body.txt localhost:8081`

where http_body.txt has the following content:

```
------=_Part_0_1438842057.1436359176644
Content-Type: application/soap+xml; charset=utf-8
Content-Id: <root>

<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope"
            xmlns:a="http://www.w3.org/2005/08/addressing">
   <s:Header>
      <a:Action s:mustUnderstand="1">urn:ihe:iti:2007:ProvideAndRegisterDocumentSet-b</a:Action>
      <a:MessageID>urn:uuid:a2808b83-aab0-41bd-b42e-39ef0b96fbcb</a:MessageID>
      <a:ReplyTo>
         <a:Address>http://www.w3.org/2005/08/addressing/anonymous</a:Address>
      </a:ReplyTo>
      <a:To s:mustUnderstand="1">http://ihexds.nist.gov:12090/tf6/services/xdsrepositoryb?wsdl</a:To>
   </s:Header>
   <s:Body>
      <xdsb:ProvideAndRegisterDocumentSetRequest xmlns:xdsb="urn:ihe:iti:xds-b:2007"
                                                 xmlns:rs="urn:oasis:names:tc:ebxml-regrep:xsd:rs:3.0"
                                                 xmlns:lcm="urn:oasis:names:tc:ebxml-regrep:xsd:lcm:3.0"
                                                 xmlns:rim="urn:oasis:names:tc:ebxml-regrep:xsd:rim:3.0"
                                                 xmlns:xop="http://www.w3.org/2004/08/xop/include">
         <xdsb:Document id="urn:uuid:18d13225-ba9d-47db-bb2b-53fba3a42a49">
            <xop:Include href="attachment1"/>
         </xdsb:Document>
      </xdsb:ProvideAndRegisterDocumentSetRequest>
   </s:Body>
</s:Envelope>

------=_Part_0_1438842057.1436359176644
Content-Type: application/octet-stream
Content-ID: attachment1

a blank file with a name in it
test
------=_Part_0_1438842057.1436359176644--
```