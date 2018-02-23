# Error Handling

Unless XACT_ABORT is ON, a transaction will not automatically rollback if an error is encountered 
unless it's severe enough to kill the connection. XACT_ABORT defaults to OFF.

