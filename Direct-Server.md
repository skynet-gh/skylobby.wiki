If you want to host a direct connect server outside of your local network, and avoid port
forwarding, this guide is for you.

You will need a host, for example a Linux machine from a popular provider like [Digital
Ocean](https://digitalocean.com) or [OVH](https://ovhcloud.com).

Navigate to the [GitHub actions for skylobby](https://github.com/skynet-gh/skylobby/actions) and
find the most recent `GraalVM Native Image Build`, for example [for 0.8.35 it is here](https://github.com/skynet-gh/skylobby/actions/runs/2441372716).

Download the Linux binary there, SCP it to your server, then extract it with:

```
unzip skylobby-linux.zip
chmod +x skylobby
```

Now you can run the direct connect server with

```
./skylobby direct --username host
```

And you should be able to connect from your desktop clients and control the server with chat
commands.
