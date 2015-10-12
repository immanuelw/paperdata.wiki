Server Deployment

Install paperdata package with python setup.py install
mv alembic.dist to package root and rename to alembic.ini, then add user credentials.

To deploy, first git clone paperdata.
Install vagrant
Inside paperdata/paper/site/search/configs, launch vagrant up (vagrant ssh on subsequent visits)
Website should launch on vagrant server.
