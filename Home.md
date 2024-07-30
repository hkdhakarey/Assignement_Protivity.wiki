<html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:w="urn:schemas-microsoft-com:office:word" xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882" xmlns="http://www.w3.org/TR/REC-html40"><head><meta name=ProgId  content=Word.Document ><meta name=Generator  content="Microsoft Word 14" ><meta name=Originator  content="Microsoft Word 14" >
</head><body style="tab-interval:21pt;text-justify-trim:punctuation;" ><!--StartFragment--><p class=MsoNormal ><b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-weight:bold;font-size:11.0000pt;" >Challenge</span></b><b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-weight:bold;font-size:11.0000pt;" ><o:p></o:p></span></b></p><p class=MsoNormal ><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Build a C# AspNetCore REST API, with an in-memory SQLite DB. Use .net 7.0.</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=MsoNormal ><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >3 endpoints / routes</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p>
Route | Description
-- | --
POST /api/customers | create a customer
GET /api/customers/GUID | return a customer by ID
GET /api/customers/int | return customers of a certain age
PATCH /api/customers/GUID | PATCH a customer name or date of birth

<p class=MsoNormal ><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p>&nbsp;</o:p></span></p><p class=MsoNormal ><b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-weight:bold;font-size:11.0000pt;" >Additional Functional Requirements</span></b><b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-weight:bold;font-size:11.0000pt;" ><o:p></o:p></span></b></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l2 level1 lfo1;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Whenever a new customer record is created (i.e. POST endpoint), call an API to generate a profile image for the customer</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l2 level1 lfo1;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Use the following API call: https://ui-avatars.com/api/?name=</span><b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-weight:bold;font-size:11.0000pt;" >&lt;FULL_NAME&gt;</span></b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >&format=svg</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l2 level1 lfo1;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >e.g. https://ui-avatars.com/api/?name=John+Doe&format=svg</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l2 level1 lfo1;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Store the returned SVG data in a new field in the customer record.</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=MsoNormal ><b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-weight:bold;font-size:11.0000pt;" ><o:p>&nbsp;</o:p></span></b></p><p class=MsoNormal ><b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-weight:bold;font-size:11.0000pt;" >Implementation Requirements</span></b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" > (things we want to see)</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l0 level1 lfo2;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Separate Functions (i.e. front door / entry point), business logic and data manager projects / layers</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l0 level1 lfo2;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Validation and error messages returned to callers</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l0 level1 lfo2;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Dependency Injection</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l0 level1 lfo2;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Use of code first Entity Framework</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l0 level1 lfo2;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Unit tests using xUnit, Moq and FluentAssertions</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=MsoNormal ><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p>&nbsp;</o:p></span></p><p class=MsoNormal ><b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-weight:bold;font-size:11.0000pt;" >Delivery</span></b><b><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-weight:bold;font-size:11.0000pt;" ><o:p></o:p></span></b></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l1 level1 lfo3;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Locally runnable (i.e. does not require deployment or publishing) e.g. F5-able in Visual Studio</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><p class=15  style="margin-left:36.0000pt;text-indent:-18.0000pt;mso-list:l1 level1 lfo3;" ><![if !supportLists]><span style="font-family:Symbol;mso-fareast-font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><span style='mso-list:Ignore;' >&#183;<span>&nbsp;</span></span></span><![endif]><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" >Solution files zipped or via Github</span><span style="mso-spacerun:'yes';font-family:Calibri;mso-bidi-font-family:Arial;
font-size:11.0000pt;" ><o:p></o:p></span></p><!--EndFragment--></body></html>