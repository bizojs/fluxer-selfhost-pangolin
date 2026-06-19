# Existing Newt instance

Setting up a Fluxer selfhost using an existing "Site" (Newt instance) within Pangolin

> [!NOTE]
> This guide assumes you have followed the [Fluxer Documentation](https://docs.fluxer.app/operator/get-started/#step-2-download-the-stack) to download all the files you need. If you haven't, do that now.

> [!IMPORTANT]
> You may need to set up your Newt instance again using docker (instead of a systemd service) in order to link the docker network for Fluxer and Newt.

---

### Create the Newt container

Somewhere else on your machine (outside of the Fluxer directory or wherever you `curl`ed the installations files to) create a new directory (for this guide, we'll call it "newt") and then create a `docker-compose.yml` file in that directory

Paste the following snippet into the docker compose file and replace the `CHANGE_ME` values with your Newt instance details:

```yml
services:
  newt:
    image: fosrl/newt
    container_name: newt
    restart: unless-stopped
    networks: [fluxer]
    environment:
      - PANGOLIN_ENDPOINT=CHANGE_ME
      - NEWT_ID=CHANGE_ME
      - NEWT_SECRET=CHANGE_ME

networks:
  fluxer:
    external: true
```

---

### Create the docker network

You will need to create the docker network to link your existing Newt and Fluxer together:

```bash
docker network create fluxer
```

> [!WARNING]
> If you have already ran `docker compose up -d` in this project, you will need to delete the `fluxer_fluxer` network that the Fluxer container created.
>
> Check if the network exists with `docker network ls`. If it exists, remove it with `docker network rm fluxer_fluxer` (make sure the stack is down before you do this - `docker compose down`)

Now in Fluxer's `docker-compose.yml`, scroll to the bottom until you find the `networks` definition and change `driver: bridge` to `external: true`:
```diff
networks:
  fluxer:
-    driver: bridge
+    external: true
```

---

### Start the stack!

It shouldn't matter which order you start the stack since Newt will keep retrying until caddy is ready, but for good practice, start the Fluxer container first:

`docker compose up -d` in the directory where the Fluxer files are

then run `docker compose up -d` in the newt directory we created earlier.

---

### Pangolin resource

Now to add the resource in pangolin.

1. Go to your Pangolin dashboard
2. Go to `Resources > Public` then click the `Add Resource` button
3. Give it a name, and then in the subdomain and base domain, make sure it matches up with the `FLUXER_DOMAIN` value in the `.env` file
4. In the Targets Configuration, click `Add Target`
5. For the site, select the site you created earlier
6. Select `http` from the dropdown
7. Put `caddy` as the host
8. Use `80` as the port
9. Click `Create Resource`

If everything went to plan, you should now be able to open the `FLUXER_DOMAIN` in your browser and go through the Fluxer setup to create the admin account!
