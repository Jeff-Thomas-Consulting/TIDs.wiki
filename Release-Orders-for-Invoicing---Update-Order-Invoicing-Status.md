## Description / Request:
Good morning, Jeff!

 
Can you please release the below orders for invoicing, please?

 
<img width="904" height="144" alt="image" src="https://github.com/user-attachments/assets/68f568b8-9206-4beb-b5fe-d31fe9106178" />

 
Thank you,

 
## Solution / Result:
* Connect to the SQL Server (Raptor3) and copy the code below.
* Use the following SQL Code to update the orders from ready to ship to shipped.
* Change COORD# = to the correct order number.


`USE [QS36F]
GO

UPDATE [dbo].[MCONTNS]
   SET [CORDYI] = 'S'
 WHERE COORD# = 269630 and CORDYI <> 'I'
GO`


