## Requirements
* Docker
* A Matrix homeserver that supports application services (e.g. [Synapse](https://github.com/matrix-org/synapse))

## Setup
Docker images are hosted on [dock.mau.dev](https://mau.dev/tulir/mautrix-hangouts/container_registry)

0. Create a directory for the bridge and cd into it: `mkdir mautrix-hangouts && cd mautrix-hangouts`.  
   **N.B.** The docker image will `chown` its `/data` directory to UID 1337. The commands below mount the working directory as `/data`, so make sure you always run them in the correct directory.
1. Pull the docker image with `docker pull dock.mau.dev/tulir/mautrix-hangouts:latest`.
2. Run the container for the first time, so it can create a config file for you:
   ```
   docker run --rm -v `pwd`:/data:z dock.mau.dev/tulir/mautrix-hangouts:latest
   ```
3. Update the config to your liking. Don't forget to change the `address` and `domain` to match those of your server. Don't change the database URI if using SQLite.
4. Generate the appservice registration by running the container again, same command as above.
5. Add the path to the registration file to your Synapse's `homeserver.yaml` under the `app_service_config_files` section:
`app_service_config_files: ["/path/to/your/mautrix-hangouts/registration.yaml"]`
6. Restart Synapse to apply changes.
7. Run the bridge:
   ```
   docker run --restart unless-stopped -p 29320:29320 -v `pwd`:/data:z dock.mau.dev/tulir/mautrix-hangouts:latest
   ```

## Upgrading
1. Pull the new version (setup step 1)
2. Start the new version (setup step 7)

## Docker compose
Create a directory as in step #0 and create `docker-compose.yml` that contains something like this:
```yaml
version: "3.7"

services:
  mautrix-hangouts:
    container_name: mautrix-hangouts
    image: dock.mau.dev/tulir/mautrix-hangouts:latest
    restart: unless-stopped
    volumes:
    - .:/data
```

Use `docker-compose up -d` to start, `docker-compose stop` to stop and `docker-compose pull` to update.