## SSH Key Setup

Follow these steps to set up your SSH key for seamless authentication.

Copy your SSH key to the remote server using the following command:

```bash
ssh-copy-id -i ~/.ssh/<your-private-key-name> -p <port> <username>@<ip-address>
````

This command securely copies your SSH key to the remote server, enabling passwordless authentication.

Next, open the SSH configuration file:

```bash
vim ~/.ssh/config
````

Add the following lines to the file:

```bash
Host <preferred-ssh-name>
    User <username>
    Port <port>
    HostName <ip-address>
    IdentityFile ~/.ssh/<your-private-key-name>
````

Save the file and exit. You can now easily connect to the remote server using the configured SSH host.
Ensure that you replace `your-private-key-name`, `username`, and `ip-address` with the appropriate values specific to your setup.

These steps will enable secure and convenient access to your remote server. Enjoy seamless authentication with your SSH key!


:tada: Then you can connect to the server successfully in this way:
```bash
ssh <preferred-ssh-name>
````

