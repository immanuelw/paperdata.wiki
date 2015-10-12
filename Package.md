paperdata

Modules
-------
convert | time conversions
memory | memory checking
schema | schema table creation

Subpackages
-----------
calibrate | calibration and conversion uv files into timestream hdf5 files

data | (main subpackage) adding, updating, moving, and deleting files, observations, and entries in the paperdata database

	Modules
	-------
	dbi | paperdata database interface
	data_db | paperdata database tables schema
	file_data | shared file metadata parsing functions
	uv_data | shared uv file data parsing functions

	Scripts
	-------
	add_files | add files and observations to paperdata database
	backup_db | paperdata database backup
	create_db | instantiate paperdata tables
	current_db | create file containing table describing current state of database
	delete_files | delete files contained in database and update entries
	distill_bridge | pull information about files from paperdistiller database into paperdata database
	distill_files | adds files to paperdistiller database
	feed_bridge | pulls information about files from feed table into paperdistiller database
	feed_files | adds files to feed table
	move_files | moves files contained in database and update entries
	reload_db | crawls folio for all uv files in case of catastrophic database failure
	restore_db | restores database from backup
	schema_db | schema file generation
	test_db | tests most scripts for pipeline

dev | dev version of data subpackage, for testing new features

distiller | access to paperdistiller database and its features

	Modules
	-------
	dbi | distiller database interface
	distiller_db | distiller database tables schema

	Scripts
	-------
	backup_db | ganglia database backup
	md5 | md5sum updates
	schema_db | schema file generation

ganglia | logging of and access to host information

	Modules
	-------
	dbi | ganglia database interface
	ganglia_db | ganglia database tables schema

	Scripts
	-------
	add_data | host machines data collection
	backup_db | ganglia database backup
	monitor_still | paperdistiller compression monitoring
	schema_db | schema file generation

site | websites built on flask for accessing the paperdata database

	Modules
	-------
	db_utils | functions to facilitate access to various databases through python
	flask_app | instantiates databases, login managers, and apps
	misc_utils | miscellaneous functions shared by both websites
	user_command | creation of user for website

	Subpackages
	-----------
	admin | creates admin website for paperdata
	search | creates search website for paperdata, to be used by those in the collaboration
