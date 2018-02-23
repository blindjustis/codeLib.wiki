# Working with Sql Server Snapshots

The datbase used as an example is called TrunkMVP, and teh snapshot names are derived from that

create
	create database TrunkMVP_initial
			on (
				Name = CB_DATA,							-- file group in database to snap
				FILENAME ='c:\temp\TrunkMVP_initial.ss'  -- location of snapshot
			) as snapshot of TrunkMVP        
	go

NOTE the store name CD_DATA in this case, is found from 

	SELECT  name  FROM sys.master_files  where type = 0 and UPPER(DB_NAME(database_id))= 'TrunkMVP'`


restore

	restore database TrunkMVP from database_snapshot = 'TrunkMVP_initial'
	go
	
delete

	drop database TrunkMVP_initial
	go