<details>
      <summary>Get (/PSIGW/RESTListeningConnector/PSFT_EP/GetAccountProgramValidation.v1/BPOM_BNK_CARD_NO/{BPOM_BNK_CARD_NO}/BPOM_PRG_NBR/{BPOM_PRG_NBR})   <small>Get Award Bank Card Details</small></summary>

#### Get all activities
  <details>
    <summary><small>Parameters</small></summary><p>

Name | Description | Data Type| Length 
--- | --- | --- | ---
BPOM_BNK_CARD_NO| Bank Card Number | Character | 9 
BPOM_PRG_NBR | Program Number | Character | 15 

  </p></details>

  <details>
    <summary><small>Responses</small></summary><p>

#### Code	Description
##### 200	OK
	
Example Value
```
{
  "RETURN_CODE": 0
}
```


	
##### 400    Bad Request
	


Example Value
```
{ 
  "ERROR_MSG": " Invalid Program Number Passed -  (400,1) BPOM0058_HANDLER.AWD_CRD_PRGM_VLDN.OnExecute Name:OnRequest PCPC:832 Statement:20 (400,1)"
}
```

  </p></details>

</details>