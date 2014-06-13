Creating a droplet and making it your server in Digital Ocean requires time and most of the times it requires a lot of searching. In this article I will be showing how to create a LAMP Server, install iRedMail and setup Wordpress to use SSH as a FTP option.

## 1st - Create your droplet

I'm using [Digital Ocean](https://www.digitalocean.com/?refcode=e9bbe1bb8c6a) as my main server provider. It supports a full VPS (virtual private server) and it's price is as low as a shared server. The best of it is that you can set-it-up in the way that you need.

If you haven't signed up to [Digital Ocean](https://www.digitalocean.com/?refcode=e9bbe1bb8c6a) do it so and when there create a Small Ubuntu Server. The server name doesn't necessarily requires to be the same name as your domain. I'm actually using a structure that is domain-srv-number, but you can use anything you want. For instance, you can use book characters or names. Think about Harry Porter or Lord of The Rings. There is enough names there to create a full warehouse of servers.

There are a few more steps to create your droplet so use this article as reference: [How to Create Your First Digital Ocean Droplet VPS](https://www.digitalocean.com/community/tutorials/how-to-create-your-first-digitalocean-droplet-virtual-server)

## 2nd - SSH to your server

From now on most of your actions will be done on the droplet just created and for that you will need to SSH into your droplet.

If you are on a Windows machine I suggest that you install ```GIT Bash```. It will give you a set of tools that will allow you to work as a Linux Environment and thus making easier to work with your droplet.

To SSH to your droplet do:

```
ssh -l root [YOUR_DROPLET_IP_ADDRESS]
```
It will log you in as a root and it will ask for your password.