# Immich-QNAP-Docker
A docker compose file Immich and QNAP NAS.

I used the following composer file [`docker-compose-qnap-v3-berlin.yml`](immich-compose-qnap-v3-berlin.yml) to install Immich on my
QNAP NAS via the Container Station. It's based on the original `docker-compose.yml` file
from the Immich documentation, but it doesn't require a `.env`-file, because
I didn't know how to set it up using the QNAP Container Station UI.

The file can be easily uploaded via the UI; the rest happens automatically. Before uploading,
be sure to change the PostgreSQL password in both instances in the file. ;-)
