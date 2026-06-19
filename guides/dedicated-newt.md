# Dedicated Newt instance

Setting up a Fluxer selfhost using a dedicated "Site" (Newt instance) within Pangolin

> [!NOTE]
> This guide assumes you have followed the [Fluxer Documentation](https://docs.fluxer.app/operator/get-started/#step-2-download-the-stack) to download all the files you need. If you haven't, do that now.

---

### Create Site in Pangolin
1. Open your Pangolin dashboard and create a new site.
2. Fill out the `Name` field
3. Copy your `Endpoint`, `ID` and `Secret` keys to a temporary file somewhere. You will use these when setting up your newt image.
4. Click the `Create` button. Don't worry about any of the other "Install Site" options.

---

### Configure Newt secrets in your `.env` file
1. Open your `.env` file
2. Add these values to the bottom of it and replace the `CHANGE_ME` values with the ones you copied from your Pangolin dashboard:
    ```
    PANGOLIN_ENDPOINT=CHANGE_ME
    PANGOLIN_NEWT_ID=CHANGE_ME
    PANGOLIN_NEWT_SECRET=CHANGE_ME
    ```
3. Save the file

> [!IMPORTANT]
> This guide also uses the caddy site address variable from the cloudflared documentation that Fluxer provides. So if you haven't already, set your `FLUXER_CADDY_SITE_ADDRESS` env variable to `:80` - the `:` there is important, don't leave it out!

---

### Add `newt` image to the stack
1. Open the `docker-compose.yml` file
2. At the bottom of `x-fluxer-env` where env variables are defined, add the following values:
    ```
      PANGOLIN_ENDPOINT: ${PANGOLIN_ENDPOINT:?set PANGOLIN_ENDPOINT in .env}
      PANGOLIN_NEWT_ID: ${PANGOLIN_NEWT_ID:?set PANGOLIN_NEWT_ID in .env}
      PANGOLIN_NEWT_SECRET: ${PANGOLIN_NEWT_SECRET:?set PANGOLIN_NEWT_SECRET in .env}
    ```
> [!NOTE]
> Put these below the last existing env variable - at the time of making this guide, it's `FLUXER_MEDIA_PROXY_UPLOAD_RELAY_ENDPOINT`. Also make sure this is ABOVE where the `x-fluxer-service: &fluxer-service` defintion is
3. Add the newt image to the top of the `services` block:
   ```yml
   services:
      newt:
        image: fosrl/newt
        container_name: newt
        restart: unless-stopped
        networks: [fluxer]
        environment:
          - PANGOLIN_ENDPOINT=${PANGOLIN_ENDPOINT}
          - NEWT_ID=${PANGOLIN_NEWT_ID}
          - NEWT_SECRET=${PANGOLIN_NEWT_SECRET}
        depends_on:
          - caddy
      # ... rest of services untouched
   ```
4. Save the file

---

### Start the stack!

At this point you should be good to start the container using `docker compose up -d` in the directory containing your `docker-compose.yml` file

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
