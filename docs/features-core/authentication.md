---
image: images/authentication-header.png
---

# Authentication

## Overview
RaspAP's login is used to authenticate with an encrypted password stored on the local filesystem. This familiar web-based dialog is compatible with password managers which are often used (and recommended) to autofill strong passwords.

![](../images/authentication-header.png){: style="width:580px"}

The default administrator credentials are:

  **Username:** `admin`  
  **Password:** `secret`  

After performing the initial login, it is _strongly recommended_ to change these default credentials on the **Authentication > Basic** tab. This is a first-line defense against unauthorized users taking control of your wireless network.

## Required password change
RaspAP requires the administrator to replace the default password. A grace period of three logins with the default `secret` password is allowed, during which you may use RaspAP as usual. On the next login with the default password, the login dialog prompts you to **Set a new password** before continuing.

Enter a new password of at least 8 characters, repeat it and choose **Save password**. You will then be taken to RaspAP's dashboard. Until the new password is saved, the rest of the interface is unavailable for this session; the only other option is to log out. The username is not changed by this step; you may change it at any time on the **Authentication > Basic** tab.

!!! note "Note"
    The grace period applies only to the administrator account. The [limited privilege user](#limited-privilege-user-role) is not prompted to change their password.

Logins with the default password are counted in the file `/etc/raspap/raspap.logins`, so a reboot does not reset the count. The counter is removed once the default password is changed, either from the prompt described above or from the **Authentication > Basic** tab. If the default password is later [restored](#restoring-defaults), the full grace period applies again.

### Customizing the grace period
The number of logins allowed with the default password is set by the `RASPI_AUTH_GRACE_LOGINS` constant in RaspAP's [configuration file](../get-started/defaults.md#managing-config-values), `/var/www/html/includes/config.php`:

```
// Enable basic authentication for the web admin.
define('RASPI_AUTH_ENABLED', true);
define('RASPI_AUTH_GRACE_LOGINS', 3);
```

To change the grace period, edit this value. For example, setting it to `0` removes the grace period entirely, so the password change is required on the very first login. A larger value allows more logins before the change is required. The new value takes effect on the next login.

!!! warning "Important"
    If `RASPI_AUTH_GRACE_LOGINS` is not defined, no grace logins are allowed and the password change is required on the first login with the default password. This is the case for installs upgraded from an earlier version, since upgrades preserve your existing `config.php`. To restore the grace period on an upgraded install, add the `define('RASPI_AUTH_GRACE_LOGINS', 3);` line shown above to your `config.php`.

### How secure is RaspAP's login?
The administrator login should not be considered secure on its own, especially over plain HTTP. This is because the username and password are sent over your network in plain text. Without an additional encryption layer, credentials are vulnerable to interception via man-in-the-middle (MITM) attacks or by packet sniffing.

This may not be a concern if your network is isolated behind a router or firewall. However, if your RaspAP installation is accessed over the internet, additional security measures are available and recommended. These are described in the next sections.

## Best security practices
The overall security of your RaspAP install can be greatly enhanced by applying some rudimentary changes to it. Taken together, these have the effect of hardening your router against potential external threats.

### Using HTTPS/TLS
RaspAP's administrator login can be made secure if transmitted over HTTPS, which encrypts the entire communication channel. For this reason, RaspAP has simplified the process of creating [locally-trusted SSL certificates](../features-core/ssl.md) with the [Quick installer](../features-core/ssl.md#creating-a-certificate). When HTTPS/TLS is enabled with a RaspAP install, this authentication process is significantly more secure. 

### Using a strong passphrase
In most scenarios, a potential attacker can only access RaspAP's login prompt if they are already associated with your wireless access point. To mitigate this, change the default `RaspAP` SSID and choose a strong pre-shared key (PSK) or passphrase. RaspAP will automatically generate a secure passphrase for you, as illustrated below:

![](https://github.com/user-attachments/assets/416d32fc-0163-40d9-9e7f-c4d256d3f715){: style="width:420px"}

On the **Hotspot > Security** tab, click or tap the magic icon :fontawesome-solid-wand-magic-sparkles: next to the PSK input. Choose **Save settings** followed by **Restart hotspot**. Thereafter, you may share RaspAP's QR code with your wireless clients to assist them with authentication.

!!! tip Tip
    Given RaspAP's popularity, assume that both the default admin login credentials _and_ the default access point SSID and password are well known to third-parties. Failure to change these default settings is an invitation to attackers.

### Access point settings
RaspAP enables Wi-Fi Protected Access 2 (WPA2) as the default security type for the access point. This includes support for AES-based encryption and a multi-step 4-way handshake. For greater security, the newer [WPA3 standard](ap-basics.md#wpa3-personal) increases the key length to 192 bits (compared with the 128-bit key used by WPA2), further improving the password defense strength.

## Custom user avatars
:octicons-beaker-24: Experimental

The default administrator user icon may be replaced with a custom one of your choosing. From the **Avatar** tab, click or tap on the existing avatar to upload a new one. The new custom avatar will be displayed in RaspAP's header.

![type:video](../images/avatar.mp4){: style="width: 397px; height: 478px;"}

Image files of type `.jpg`, `.gif` or `.png` up to a maximum of 2 MB are supported. To restore the avatar to the default, choose **Reset avatar**.

## Limited privilege user role
:octicons-beaker-24: Experimental

The administrator may enable a user who is able to access RaspAP's management interface, but is restricted in their ability to modify the existing configuration. In this case, the limited privilege user may configure a wireless client connection on the **WiFi client** page, but is unable to change any other settings. 

This is useful in a multi-user environment where the admin user may want to initially configure a wireless router, and then delegate client connection duties to other users of the network.

![](https://github.com/user-attachments/assets/afe63740-5e1b-4b64-a325-b282fdfbecd2){: style="width:420px"}

To enable the limited privilege user, slide the corresponding toggle on the **Basic** tab, enter the limited privilege user's login and password and choose **Save settings**. The current admin user will be prompted to logout. Thereafter, the limited privilege user role will be active. The limited user may then login with the credentials you've defined. To disable the limited privilege user role, simply login with the administrator account again.

## Session management
The default PHP session timeout is defined as 24 minutes (1440 seconds). When this timeout is reached stored data will be seen as "garbage" and cleaned up by the garbage collection process.

Previously, if a page was submitted after the session had expired, RaspAP would return a [CSRF token error](../faq.md#token). Usually the page could simply be refreshed to generate a new session token. Now, when the logged-in user's session expires, the login dialog will appear prompting them to reauthenticate.

This behavior is in line with many modern router implementations, which redirect an administrative user to a login page after a period of inactivity. This has the effect of enhancing security in the event the router is left unattended.

## Failed login limit
To slow down attempts to guess a password, RaspAP limits the number of failed logins. By default, after five failed logins from the same client address, further logins from that address are refused for five minutes (the lock time), counted from the last failed login. During this time the password is not checked, and the login dialog displays a message such as the following:

```
Too many failed logins. Try again in 5 minutes.
```

Other clients are not affected and may log in as usual. A successful login clears the count of failed logins for the client's address. If the lock time passes without a failed login from an address, its count also starts again from zero.

The limit applies to the login dialog, including logins by the [limited privilege user](#limited-privilege-user-role), as well as to the **Admin login** on the **Authentication > Login** tab, which is displayed while the limited privilege user role is enabled.

!!! note "Note"
    Clients are identified by their IP address. If several clients connect to RaspAP from the same address, for example through a reverse proxy, they share a single count of failed logins.

### Customizing the limit
The number of failed logins and the lock time, in seconds, are set by the `RASPI_LOGIN_MAX_FAILURES` and `RASPI_LOGIN_LOCK_TIME` constants. These constants are not included in the default `config.php`. To change the limit, add them to RaspAP's [configuration file](../get-started/defaults.md#managing-config-values), `/var/www/html/includes/config.php`. For example, the following values allow ten failed logins and set a lock time of 15 minutes:

```
define('RASPI_LOGIN_MAX_FAILURES', 10);
define('RASPI_LOGIN_LOCK_TIME', 900);
```

The new values take effect on the next login attempt. If these constants are not defined, the defaults of `5` failed logins and `300` seconds are used.

## Restoring defaults
Login credentials are stored in `/etc/raspap/raspap.auth`. The password is encrypted and cannot be edited manually. If you've forgotten your admin login or wish to temporarily reset the defaults, you may do so by simply deleting this file:

```
sudo rm /etc/raspap/raspap.auth
```

This will restore the default admin login and password pair. As with a new install, the [password change](#required-password-change) will be required after the grace period of logins with the default password.

!!! note Note
    RaspAP uses PHP's built-in `password_hash` function which leverages the Blowfish (`CRYPT_BLOWFISH`) algorithm. Blowfish is an adaptive hashing algorithm that is widely considered to be very secure.

## Discussions
Questions or comments about RaspAP's authentication? Join the [discussions here](https://github.com/RaspAP/raspap-webgui/discussions/).

