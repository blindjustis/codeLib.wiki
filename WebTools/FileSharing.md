# File sharing from online storage

##Dropbox

To dispaly images from dropbox in a web page, the provided link url must change:

Replace `www.dropbox.com` with `dl.dropboxusercontent.com`

So https://www.dropbox.com/s/o2g5qoamijtv3pz/79ce1c7012897f25d0a83640a8b666e5.jpg becomes https://dl.dropboxusercontent.com/s/o2g5qoamijtv3pz/79ce1c7012897f25d0a83640a8b666e5.jpg

Note - check out any cross domain issues (website v dl.dropboxusercontent.com content)

## Onedrive
Select the image and select Embed then Generate.

A url will be created like :

https://decqga.dm2302.livefilestore.com/y4mOBVJ8tz25CG2bN0v2X0FtVP9GMUsmZSNts__EU1QSBKxUnblYqS5y9s7J-05uKRhSqJ598aOfRkwtB6klSzpOS0uBJP6a9Oa-3Zq-rEv106zQ15bJx2EczkRKP3f2St8VWAY8pSOS4l18HNr1mZNXJgyhBIGJDrU5unwcYmUAHSIwwNBLDCcTx0Wwctk-uYL5Jl6zhqIMQA9JlhZiGorHA?width=640&height=960&cropmode=none

## Google Drive
Seems to need a bearer token in the Get request...