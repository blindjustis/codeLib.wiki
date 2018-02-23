# High Level File Operations

	import shutil
	import os
	import inspect
	
	
	# in copies, if the last path has no directory asume the irectory does not change
	# not normal behavior at the command line, but usefull in most automation scenarios
	# where you dont care about pwd
	def fix_path(src_path, destination_path):
		if os.path.dirname(destination_path) == '':
			return os.path.join(os.path.dirname(src_path), destination_path)
		else:
			return destination_path
		
	#get the current path relative to the current script
	def get_path():
		this_path = os.path.split(inspect.getfile(inspect.currentframe()))[0]
		return os.path.realpath(os.path.abspath(this_path))
	
Allows:

	def pwd():
		"""Find pythons current working directory"""
		return os.getcwd()
	
	
	def cp(src_path, destination_path, *args):
		"""Copy a file or tree"""
		destination_path = fix_path(src_path, destination_path)
		if 'r' in args:
			shutil.copytree(src_path, destination_path)
		else:
			shutil.copy(src_path, destination_path)
	
	
	def mv(src_path, destination_path):
		"""move a file or tree"""
		destination_path = fix_path(src_path, destination_path)
		shutil.move(src_path, destination_path)
	
	
	def rm(target_path, *args):
		"""delete a file or a tree - add 'r'  as in rm( path,'r') to remove a tree"""
		if 'r' in args:
			shutil.rmtree(target_path)
		else:
			os.remove(target_path)
