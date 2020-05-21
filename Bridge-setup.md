## Requirements
* Python 3.6 or higher with `pip` and `virtualenv` (Python 3.7 or higher is recommended)
* A Matrix homeserver that supports application services (e.g. [Synapse](https://github.com/matrix-org/synapse))

## Production setup
0. Create a directory for the bridge.
1. Set up a virtual environment.
   1. Create with `virtualenv -p /usr/bin/python3 .`
   2. Activate with `source ./bin/activate`
2. Install the bridge with `pip install --upgrade mautrix-hangouts`
   * If you want the master branch instead of a release, use `pip install --upgrade https://github.com/tulir/mautrix-hangouts/tarball/master#egg=mautrix-hangouts`.
3. Copy `example-config.yaml` to `config.yaml`.
4. Update the config to your liking. You'll at least need to change the homeserver settings. You also need to add your homeserver in the permissions section and the auth server.
5. Generate the appservice registration with `python -m mautrix_hangouts -g`.
   You can use the `-c` and `-r` flags to change the location of the config and registration files.
   They default to `config.yaml` and `registration.yaml` respectively.
6. Add the path to the registration file to your Synapse's `homeserver.yaml` under `app_service_config_files`. Restart Synapse to apply changes.
7. Create the database with `alembic upgrade head`. If you have a custom config path, use `alembic -x config=/path/to/config.yaml upgrade head`
8. Run the bridge `python -m mautrix_hangouts`.

### Upgrading
1. Run the bridge install command again (install step #2).
2. Update the database with the command in install step #7.

## Development setup
0. Clone the repository.
1. _Optional, but strongly recommended:_ Set up a virtual environment.
   1. Create with `virtualenv -p /usr/bin/python3 .venv`
   2. Activate with `source .venv/bin/activate`
2. Install dependencies with `pip install -r requirements.txt`
3. Continue from step #3 of production setup.

### Upgrading
1. Pull changes from Git.
2. Update dependencies with `pip install --upgrade -r requirements.txt`.
   * If you installed optional dependencies, run the same `pip` command as when installing them, but with `--upgrade`
3. Update the database with the command in install step #7.