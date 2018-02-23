# Basic Commands

Load files

	Set-ExecutionPolicy -ExecutionPolicy Bypass -Force

cd
	set-location [path]

tail
	Get-Content filename -Tail 10

tail -f
	Get-Content filename -Wait -Tail 10


## useful snippets

	dir |? {$_.CreationTime -lt (get-date).AddDays(-8)} | del -whatif

delete files older than 7 days
(remove the -whatif to make it do the delete rather than just report)