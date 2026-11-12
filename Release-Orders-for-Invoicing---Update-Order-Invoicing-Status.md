## Description / Request:
Good morning, Jeff!
 
Can you please release the below orders for invoicing, please?
 

 
Thank you,

 
## Solution / Result:
* Connect to the SQL Server (Raptor3) and copy the code below.
* Use the following SQL Code to update the orders from ready to ship to shipped.
* Change COORD# = to the correct order number.


`USE [QS36F]`
`GO`

`UPDATE [dbo].[MCONTNS]`
   `SET [CORDYI] = 'S'`
 `WHERE COORD# = 269630 and CORDYI <> 'I'`
`GO`


SQL

`USE [QS36F]
GO

UPDATE [dbo].[MCONTNS]
   SET [CORDYI] = 'S'
 WHERE COORD# = 269630 and CORDYI <> 'I'
GO`


