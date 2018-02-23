# Command line snippets for iis

Flush the log buffer:
    netsh http flush logbuffer
    
remove a certificate (note this is port 44300 all addresses):
    netsh http delete sslcert ipport=0.0.0.0:44300
    
Add a certificate (note this is port 44300 all addresses, cert thumbprint, any guid for  123a1111-2222-3333-4444-bbbbcccdddee):
    netsh http add sslcert ipport=0.0.0.0:44300 certhash=your_cert_hash_with_no_spaces appid={123a1111-2222-3333-4444-bbbbcccdddee}