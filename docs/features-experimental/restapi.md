---
image: images/restapi-header.png
---

# RestAPI

![restful-api](../images/restapi-header.png){: style="width:640px"}

## Overview
:octicons-beaker-24: Experimental 

RaspAP includes support for stateless client-server data exchange via a high performance RESTful API. This allows clients to communicate with the API over HTTP with standard methods such as GET and POST and receive responses in JSON. RaspAP's API is powered by [FastAPI](https://fastapi.tiangolo.com/), one of the [fastest Python frameworks available](https://fastapi.tiangolo.com/#performance).

FastAPI makes use of the [Uvicorn](https://www.uvicorn.org/) ASGI web server implementation for Python. This is a minimal, low-level server interface for asynchronous frameworks.

## Use cases
A RESTful API operates asynchronously, making it suited for building microservices&#151;small, independent services that function in the context of larger applications. Examples might include a dashboard widget or other integration that consumes JSON data from the API to perform live monitoring of RaspAP's operational state.

Using the API's POST methods (to be announced soon), RaspAP's functions may even be remotely controlled outside of its regular web interface. 

## Installation
The RestAPI may be optionally installed by the [Quick installer](../get-started/quick-installer.md). To install RestAPI support, respond by pressing ++enter++ to accept the default ++y++ option at the following prompt:

```
RaspAP Install: Configure RestAPI
Install and enable RestAPI? [Y/n]:
```

!!! tip "Tip"
    The RestAPI is enabled by default in RaspAP's [Docker container](../features-experimental/restapi.md#docker-support), so if you choose this option there is nothing more for you to do.

The Python language is a requirement for the RestAPI. The Quick installer will detect if Python is not installed on your system and install it for you (Python 3 is installed by default on Raspberry Pi OS). In addition, the `python3-venv` package will be installed. The following Python packages are requirements for the RestAPI:

```
fastapi
uvicorn
psutil
python-dotenv
```

These packages are installed with `pip` into a Python virtual environment in `/etc/raspap/api/venv`, separate from the system's Python. The virtual environment is owned by `root`, so the RestAPI service can use it but cannot modify it.

!!! note "Note"
    From Bookworm onwards, packages installed via `pip` must be installed into a Python Virtual Environment using `venv`. This has been introduced by the Python community, not by Raspberry Pi; see [PEP 668](https://peps.python.org/pep-0668/) for more details. Installing the RestAPI's packages in their own virtual environment meets this requirement, so the `--break-system-packages` flag is not used.

With the software requirements installed, the installer creates the `raspap-api` system user that runs the service, creates a random [API key](#generate-an-api-key) and enables the systemd `restapi.service` control file, as well as the RestAPI management UI:

```
Setting restapi service user to raspap-api
Moving restapi systemd unit control file to /lib/systemd/system/
Creating a RestAPI key
Enabling RestAPI management option
[ ✓ ok ]
```

Proceed with the Quick installer and accept the default ++y++ prompt to reboot your system as a final step.

## Configuration
Following a reboot, the RestAPI service should be up and running. You may check and control its current state by visiting RaspAP's **&nbsp;:fontawesome-solid-puzzle-piece: RestAPI** administration page. The **Status** tab will display the operational status of the `restapi.service`.

### Generate an API key
Every request to the RestAPI must be authenticated with an API key; without a key, the service refuses all requests. The Quick installer creates a random 32-character key, so the **API Key** field on the **Settings** tab already holds a key after installation. You may replace it with a new key at any time, as described below.

1. In the **API Key** field, use the magic icon :fontawesome-solid-wand-magic-sparkles: to generate a 32-character key.
2. Alternatively, you may create your own key&#151;just be sure it's of a sufficient length and complexity. A key must be 8 to 128 characters long and may contain only letters, numbers and the characters `.` `_` `~` `+` `/` `=` `-`.
3. Choose **Save settings**. Your API key is stored in `/etc/raspap/api/.env`.
4. Copy your API key to the clipboard for use in the Authorization section.

![restapi-settings](https://github.com/RaspAP/raspap-webgui/assets/229399/07fd0203-0fec-4600-84f3-88dc013abcae){: style="width:520px"}

The `restapi.service` will be automatically restarted when updating your API key. At this stage, you have a valid API key that may be used to authenticate with the RestAPI. This is described in the next section.

!!! note "Note"
    The `.env` file may be read only by `root` and RaspAP's web interface. Since the `raspap-api` user cannot read it, `systemd` passes the key to the service through the drop-in file described in the [Systemd service](#systemd-service) section.

### Authorization
Now, click or tap the RestAPI docs :octicons-link-external-16: link to open the documentation in a new window. The API docs are fully interactive, meaning you may test any of the available endpoints and receive a valid server response. Begin by choosing the green **Authorize &nbsp;:fontawesome-solid-lock:** button, shown below:

![restapi-docs](https://github.com/RaspAP/raspap-webgui/assets/229399/f5a1bd5d-8dda-4b94-96e5-94f159a2b85c){: style="width:520px"}

This will open a dialog where you may enter your API key, which will be passed as an `access_token` in the HTTP request header. Paste the key you created in the previous step into the "Value" text field and choose the **Authorize** button: 

![restapi-dialog](https://github.com/RaspAP/raspap-webgui/assets/229399/28023ea4-428a-49db-ad3e-3575ff109582){: style="width:520px"}

At this stage, the dialog should indicated "Authorized". Dismiss the dialog by choosing **Close**. You may now proceed with testing the API interactively.

## Testing endpoints
With authorization done, you may test any of RaspAP's available RestAPI endpoints. Start with the first available `/system` (Get System) endpoint. Click or tap anywhere in this endpoint's header area and choose the **Try it out** button. This endpoint takes no parameters, so you may simply use the **Execute** button to query the API. An example client request and corresponding server response are shown below.

### Client requests
Here, we can see a `curl` `GET` command with the `-H` (header) option used to specify the `access_token` and the API key as the value. The request URL in this example is `http://raspberrypi.local:8081/system` (yours may differ):

```
curl -X 'GET' \
  'http://raspberrypi.local:8081/system' \
  -H 'accept: application/json' \
  -H 'access_token: o2eycsnwzacgcukkdkxulmvcva7hou5q'
```


### Server responses
The `/system` API endpoint responds to the above request with several key pieces of data in JSON format:

```
{
  "hostname": "raspberrypi",
  "uptime": "up 23 hours, 2 minutes",
  "systime": "Sun 10 Mar 11:11:11 CET 2024",
  "usedMemory": 35.46,
  "usedDisk": 21.0,
  "processorCount": 4,
  "LoadAvg1Min": 0.14,
  "systemLoadPercentage": 3.5,
  "systemTemperature": 46.16,
  "hostapdStatus": 1,
  "operatingSystem": "Debian GNU/Linux 12 (bookworm)",
  "kernelVersion": "6.1.0-rpi4-rpi-v8",
  "rpiRevision": "Pi 3 Model B",
  "raspapVersion": "3.6.0"
}
```

The `hostapdStatus` indicates the current state of the Linux `hostapd` service, which provides the AP or hotspot. You may copy this data to the clipboard or download it from the test console, if you wish.

## Systemd service
The RestAPI is run by the `systemd` service control file `/lib/systemd/system/restapi.service`. The service runs as the `raspap-api` system user, which has no login shell and no home directory, and starts `uvicorn` with the Python interpreter of the virtual environment created during the RestAPI [installation](#installation):

``` py hl_lines="6 9"
[Unit]
Description=raspap-restapi
After=network.target

[Service]
User=raspap-api
WorkingDirectory=/etc/raspap/api
LimitNOFILE=4096
ExecStart=/etc/raspap/api/venv/bin/python -m uvicorn main:app --host 0.0.0.0 --port 8081
ExecStop=/bin/kill -HUP ${MAINPID}
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

The service doesn't depend on the user who installed RaspAP, so there is no need to edit the `User` line for your own user. The API key is passed to the service by the drop-in file `/etc/systemd/system/restapi.service.d/raspap-env.conf`:

```
[Service]
EnvironmentFile=-/etc/raspap/api/.env
```

!!! note "Note"
    The `raspap-api` user cannot read some of the files that the API reports on. For this reason, the `/wireguard`, `/ddns` and `/openvpn/{config}` endpoints return empty values: the WireGuard configurations in `/etc/wireguard` and `/etc/ddclient.conf` may be read only by `root`, and the OpenVPN client configurations only by the web server user. The `/openvpn` endpoint still lists the OpenVPN configurations and the active one.

### Earlier installations
Prior to RaspAP 3.5.10, the RestAPI's Python modules were installed outside a virtual environment, and the service ran as the `pi` user or as the user who ran the installer. Updating RaspAP from the **About** page or with the Quick installer's [`--update`](../get-started/quick-installer.md#-d-update) option copies the latest RestAPI code to `/etc/raspap/api`, creates an API key if `.env` doesn't have one and adds the drop-in file above. However, an update doesn't change the `User` or `ExecStart` lines of an existing `restapi.service`.

!!! note "Note"
    Earlier releases accepted the key `insecure` when no API key was set. This key is no longer accepted. If you never set a key yourself, copy the key created by the update from the **Settings** tab to your API clients.

To move an earlier installation to the `raspap-api` user and a virtual environment, first update RaspAP as described above, then execute the following:

```
sudo apt-get install python3-venv
sudo python3 -m venv /etc/raspap/api/venv
sudo /etc/raspap/api/venv/bin/pip install -r /etc/raspap/api/requirements.txt
sudo useradd --system --user-group --no-create-home --home-dir /nonexistent --shell /usr/sbin/nologin raspap-api
sudo install -o root -g root -m 644 /var/www/html/installers/restapi.service /lib/systemd/system/restapi.service
sudo systemctl daemon-reload
sudo systemctl restart restapi.service
```

## Docker support
The RestAPI is installed by default in RaspAP's [Docker container](../get-started/docker.md). This includes configuration of port `8081` used by the server to respond to client requests. Note that the API is also exposed on your system's WAN interface.

## Troubleshooting
The current status of the `restapi.service` is available on the **RestAPI > Status** tab. This is generally the best starting point when diagnosing common problems, such as authorization errors. Note that the service records the most recent API queries, including the requesting IPv4 client address:

```
raspberrypi python[3033]: INFO: 192.168.0.102:58844 - "GET /clients/wlan0 HTTP/1.1" 200 OK
```

If a remote client is using an invalid API key, for example, this will appear as a `403 Forbidden` server response in the **Status** console. The service also responds with `403 Forbidden` to every request if no API key is set in `/etc/raspap/api/.env`. A successful response, like the one above, will return a `200 OK` code.

You may also obtain journal entries from the service by executing `journalctl -xeu restapi.service` from the shell.

## Discussions
Questions or comments about using the RestAPI? Join the [discussion here](https://github.com/RaspAP/raspap-webgui/discussions/).
