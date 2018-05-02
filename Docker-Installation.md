Follow steps from https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04

After Installation, add your usename to docker group, in order to avoid writing **sudo** everytime

# Execute commands as root
     ```sudo su```
# Configure the “docker” group

A more permanent solution is available. I just need to add the user “ray” in the “docker” group. Changes take effect only after a log out.

# Add “ramesh” to the “docker” group

First of all, a command allows to check if the user already belongs to the “docker” group.

  ``` groups ramesh ``` 

The user “ramesh” does not belong to the group “docker”. The following command must be used.

``` sudo usermod -a -G docker ray ```

After a log out and log in of “ramesh”, any docker command can now be executed.

```sudo gpasswd -d ray docker```
