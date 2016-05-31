####Authorization/Authentication  
In each restful services of vendor make sure the authorization and authentication of user.  
For authorization of user review this [Authorization](https://github.com/primac/NESQ/wiki/Authorization) document.  
For authentication of user review this [Authentication](https://github.com/primac/NESQ/wiki/Authentication) document.  

### POST: /patient_registration

patient table exists in the respective database of the Hospital. To register a patient, the following json is passed:
   
    {
       patient_first_name: String,  
       patient_middle_name: String,  
       patient_last_name: String
    }


**patient_first_name:** Patient first name.   
**patient_middle_name:** Patient middle name.  
**patient_last_name:** Patient last name.


**Response**  

_On Success_ 
  
    It Returns the following when request is successfully processed:   
    {
       patient_first_name: String,  
       patient_middle_name: String,  
       patient_last_name: String
    }


_On Failure_  

    If the authorization header contains an invalid userid and password, one that does not allow access to the        
    respective company database, an error will be returned as follows:
    {
      error: "Authorization failure"
    }  
    If company does not exist or incorrect company, an error will be returned as follows:
    {
      error: "Incorrect company"
    }
    If user enters incorrect url, incorrect http method, syntax error or incorrect url parameters so response  
    will be:
    {
      error: "invalid request"
    }  

#### PUT: /patient_registration  

All fields of a vendor can be updated except object id of vendor.   
This service will update the vendor's information in the vendor collection. The following information will be provided:  

    {
       patient_first_name: String,  
       patient_middle_name: String,  
       patient_last_name: String
    }


**checksum:** This is a random number (current_timestamp) that is generated each time the record is updated or initially added. The checksum is used during update to make sure that the record has not changed since the last time it was retrieved.  

The service will update the vendor information in the collection. The vendor must exist in the *database* that is specified. The _id field will identify which record has to be updated.  

The checksum passed in the json must match the checksum stored in the database. If they do not match, the following error will be returned:  

> { "error": "Record changed between retrieve and update" }  

If the checksum matches then first generate a new checksum and save all of the fields passed to the service (except the object id and the checksum).  
 

**Response**  

_On Success_ 
  
    It Returns the following when request is successfully processed:   

    {    
       patient_first_name: String,  
       patient_middle_name: String,  
       patient_last_name: String
    }

_On Failure_  

    If the authorization header contains an invalid userid and password, one that does not allow access to the        
    respective company database, an error will be returned as follows:
    {
      error: "Authorization failure"
    }  
    If company does not exist or incorrect company, an error will be returned as follows:
    {
      error: "Incorrect company"
    }
    If user enters incorrect url, incorrect http method, syntax error or incorrect url parameters so response  
    will be:
    {
      error: "invalid request"
    }

#### GET: /patient_registration  
This service will find the all vendors of specified company.  
Return all of the vendors in the specified database as follows:  

    [
        {

       _id: mongoose.Schema.Types.ObjectId, 
       title: String,  
       firstName: String,  
       middleName: String,  
       lastName: String,  
       companyName: String,  
       street: [String],  
       city: String,  
       zip: String,  
       state: String,  
       country: String,  
       email: String,  
       telephoneNumber: String,  
       cellNumber: String,  
       otherTelephoneNumber: String,  
       faxNumber: String,  
       websiteName: String,  
       billingRate: String,  
       paymentTerm_oid:  mongoose.Schema.Types.ObjectId,  
       openingBalance: String,  
       openingDate: Date,  
       accountNumber: String,  
       taxId: String,  
       paymentTrack: Boolean,  
       shipVia_oid: mongoose.Schema.Types.ObjectId,  
       note: String,  
       disabled: Boolean,  
       checksum: String 

        }
    ]  
    If request is successfully processed and no data found then empty array will be returned:  
    []  
  
_On Failure_  

    If the authorization header contains an invalid userid and password, one that does not allow access to the        
    respective company database, an error will be returned as follows:
    {
      error: "Authorization failure"
    }  
    If company does not exist or incorrect company, an error will be returned as follows:
    {
      error: "Incorrect company"
    }
    If user enters incorrect url, incorrect http method, syntax error or incorrect url parameters so response  
    will be:
    {
      error: "invalid request"
    }

#### GET: /patient_registration  
Return the Vendor from the database with the id specified.   
_On Success_ 
  
    It Returns the following when request is successfully processed:   

         {

       _id: mongoose.Schema.Types.ObjectId, 
       title: String,  
       firstName: String,  
       middleName: String,  
       lastName: String,  
       companyName: String,  
       street: [String],  
       city: String,  
       zip: String,  
       state: String,  
       country: String,  
       email: String,  
       telephoneNumber: String,  
       cellNumber: String,  
       otherTelephoneNumber: String,  
       faxNumber: String,  
       websiteName: String,  
       billingRate: String,  
       paymentTerm_oid:  mongoose.Schema.Types.ObjectId,  
       openingBalance: String,  
       openingDate: Date,  
       accountNumber: String,  
       taxId: String,  
       paymentTrack: Boolean,  
       shipVia_oid: mongoose.Schema.Types.ObjectId,  
       note: String,  
       disabled: Boolean,  
       displayName: String,  
       checksum: String 

        }


_On Failure_  

    If the authorization header contains an invalid userid and password, one that does not allow access to the        
    respective company database, an error will be returned as follows:
    {
      error: "Authorization failure"
    }  
    If company does not exist or incorrect company, an error will be returned as follows:
    {
      error: "Incorrect company"
    }
    If user enters incorrect url, incorrect http method, syntax error or incorrect url parameters so response  
    will be:
    {
      error: "invalid request"
    } 


#### GET: /patient_registration 

It will GET all the **active** (disabled flag false) vendors from the vendors collection from the specified database. We will use this active vendors on other module in our application where needed.     

**Response**  

_On Success_  

    It returns the following when request is successfully processed and data exists in user collection:  
    [  
        {
        _id: mongoose.Schema.Types.ObjectId, 
        title: String,  
        firstName: String,  
        middleName: String,  
        lastName: String,  
        companyName: String,  
        street: [String],  
        city: String,  
        zip: String,  
        state: String,  
        country: String,  
        email: String,  
        telephoneNumber: String,  
        cellNumber: String,  
        otherTelephoneNumber: String,  
        faxNumber: String,  
        websiteName: String,  
        billingRate: String,  
        paymentTerm_oid:  mongoose.Schema.Types.ObjectId,  
        openingBalance: String,  
        openingDate: Date,  
        accountNumber: String,  
        taxId: String,  
        paymentTrack: Boolean,  
        shipVia_oid: mongoose.Schema.Types.ObjectId,  
        note: String,  
        disabled: Boolean,  
        displayName: String,  
        checksum: String    
        }
    ]  

    If request is successfully processed and no data found then empty array will be returned:  
    []  

_On Failure_  

    If the authorization header contains an invalid userid and password, one that does not allow access to the respective database, an error will be returned as follows:
    {
      error: "Authorization failure"
    }  
    If company does not exist or incorrect company, an error will be returned as follows:
    {
      error: "Incorrect company"
    }
    If user enters incorrect url, incorrect http method, syntax error or incorrect url parameters so response  
    will be:
    {
      error: "invalid request"
    }
     