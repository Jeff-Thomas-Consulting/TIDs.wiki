Description / Request:
Good morning, Jeff!
 
Can you please release the below orders for invoicing, please?
 

 
Thank you,

 
Holiday Schedule:
CLOSED  11/26 – 11/27/26 THANKSGINING
CLOSED  12/24 – 12/25/26 CHRISTMAS
CLOSED  12/31 – 01/01/27 NEW YEARS

Solution / Result:
Connect to the SQL Server (Raptor3) and copy the code below.
Use the following SQL Code to update the orders from ready to ship to shipped.
Change COORD# = to the correct order number.


USE [QS36F]
GO

UPDATE [dbo].[MCONTNS]
   SET [CORDYI] = 'S'
 WHERE COORD# = 269630 and CORDYI <> 'I'
GO


SQL




