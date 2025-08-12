# Extract the source code from the tarball if it hasn't already been
# unpacked and then start the Gunicorn server. This ensures the
# application code is available without having to check it directly into
# the repository. The src directory will be created when the tarball
# is extracted.
web: bash -c "if [ ! -d src ]; then tar -xzf crm-lcmb-deploy.tar.gz -C .; fi && gunicorn --worker-tmp-dir /dev/shm wsgi:lllcccmmmbbbcccrrrmmm"

