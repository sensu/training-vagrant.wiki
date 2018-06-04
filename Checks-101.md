## Check Basics

Checks are one of the fundamental building blocks to Sensu. Without them, the system (obviously) doesn't work and isn't really of any use. So let's walk through what a check looks like:

```json
{
  "checks": {
    "nginx_process": {
      "command": "check-process.rb -p nginx",
      "subscribers": [
        "proxy"
      ],
      "interval": 60
    }
  }
}
```

At its most basic, a check definition consists of:

* The opening "checks" stanza
* A check name (`nginx_process`, in this case)
* The command you want to run and its requisite flags (`check-process.rb -p nginx`)
* A `subscribers` block if you're using a [publish/subscribe](https://docs.sensu.io/sensu-core/1.2/reference/checks/#reference-documentation) method of implementing checks, or a `"standalone": true` block if you're running [standalone](https://docs.sensu.io/sensu-core/1.2/reference/checks/#standalone-checks) checks
* An `interval` block for how often you want the check to run. 

That's it. There's more you can add to checks (e.g., [`contacts`](), [handlers](https://docs.sensu.io/sensu-core/1.2/reference/handlers/), [check hooks](https://docs.sensu.io/sensu-core/1.2/reference/checks/#check-hooks)), but we'll get into those later. 

For now, you should know that the elements above comprise a super basic check to check a process and that those elements are (with few exceptions) required for a valid check. 

It's also super important that before we go any further on checks, that you familiarize (if you're not already) with the exit statuses that are provided by checks. The Sensu documentation on [check specifications](https://docs.sensu.io/sensu-core/1.2/reference/checks/#sensu-check-specification) explains it best:

* Result data is output to [STDOUT or STDERR][2]
  * For standard checks this output is typically a human-readable message
  * For metrics checks this output contains the measurements gathered by the
    check
* Exit status code indicates state
  * `0` indicates "OK"
  * `1` indicates "WARNING"
  * `2` indicates "CRITICAL"
  * exit status codes other than `0`, `1`, or `2` indicate an "UNKNOWN" or
    custom status

This is quite important when it comes to checks, and should be something that you have committed to memory.

## Installing Plugins for Checks

By default, there's only one check that is provided with Sensu out of the box: the [`keepalive`](https://docs.sensu.io/sensu-core/1.2/reference/clients/#reference-documentation) check.

_NOTE: Keepalives are a special beast within the Sensu ecosystem. They're the only check that are created on behalf of the client and function somewhat differently than a standard check._

So, given that there aren't any checks that come with Sensu, how do you "get" more checks? The answer: install them OR write your own. For the purpose of a more "101" approach, we're just going to install them. 

_NOTE: Nagios checks are also compatible with Sensu. If you can't find a check for what you need inside of the [Sensu Plugins](https://github.com/sensu-plugins) community, you can likely find a Nagios check that will do the trick._

So let's install a plugin quickly. On the "Sensu Up and Running" Vagrant VM, run the following:

```shell
sudo sensu-install -p sensu-plugins-disk-checks
```

That should get you the [Sensu disk check](https://github.com/sensu-plugins/sensu-plugins-disk-checks) plugin to do a basic free disk space check on the system and that's all you need to do to install a plugin. Before we go too much further, let's take a look at what we just did:

* `sensu-install` starts off the installation process
* `-p` specifies that we want to install the plugin (you can use `-e` for installing extensions)
* `sensu-plugins-disk-checks` is the name of the plugin we want to install (note that all plugins are prefixed with `sensu-plugins-`)

_NOTE: Sensu plugin binaries are installed to `/opt/sensu/embedded/bin`._

Cool, so there you have it. You've installed a check. Take a moment to read over the documentation of what you just installed. Most of the plugins in the community have done a great job of specifying how to use a check in their `README`. I'd also recommend going into the [`bin`](https://github.com/sensu-plugins/sensu-plugins-disk-checks/tree/master/bin) on the disk check repo just to see what's there.

If you do check out the `bin` directory, you'll notice a couple of files named `metrics-*`. I'll digress quickly and spoil some of the "201" check stuff: Sensu has more than one type of check. There are `standard`(read "status") checks and `metric` checks. The standard checks provide data on which action is to be taken. For example, I can write a ping check and if the check reports that a host is `down`, I do something about it. Conversely, if I write a `metric` style ping check, I'm just getting data on the pings (such as how long a ping takes) and I can ship that data to a TSDB for longer term storage and visibility. Ok, so we're done with installing checks. Let's continue to build on what we just did.

## Writing Your First Check

We just installed our first check, now what do we do? Well, we make it useful by creating a check. If you scroll back to the top of this article, you'll see what blocks are required when writing a check. Let's write (yes, write...don't copy/paste) a check with those same blocks and sub in the command we need to check our disk space:

```json
{
  "checks": {
    "free_disk_space": {
      "command": "check-disk-usage.rb -w 90 -c 95",
      "subscribers": [
        "dev"
      ],
      "interval": 60
    }
  }
}

```

Take a moment and read the check aloud to yourself. Yes, I know, it seems silly. But you should understand what you've just written. One thing to note here: there is a `dev` subscription in the check definition above. Why? Well, if you take a look at the [provisioning script](https://github.com/asachs01/sensu-up-and-running/blob/master/sensu-provisioning-script.sh), you'll notice that in [lines 41-49](https://github.com/asachs01/sensu-up-and-running/blob/e238c95e336adf2eedfdb8e03f36826a4b1f6231/sensu-provisioning-script.sh#L41-L49) we provide a subscription of `dev` for the client definition on the VM. You can use that subscription in any future checks that you write.

Once you've read the check definition aloud to yourself, save and exit your $EDITOR and restart the `sensu-server` process. Keep an eye on your dashboard, and you should see the check show up under your client. 

If you see it, congrats! You've written and deployed your first check by hand.

![jordan_smdh](https://media.giphy.com/media/MlbV8pZD1LyVO/giphy.gif)

Let's actually test to see if our check is working as expected. By default, the Sensu Up and Running Vagrant VM will have 40GB provisioned to it. To test our `free_disk_space` check, we'll use `dd` to create a dummy file that's ~34GB, which should kick off a `critical` alert:

```shell
sudo dd if=/dev/zero of=/home/vagrant/dummyfile bs=1G count=34 status=progress
```

Once you've confirmed that you're seeing the error in the dashboard, you can remove the `dummyfile` and move on.

Now, let's move onto some labs where we'll write and deploy a few more checks. By the end of the labs, you should feel fairly confident in writing basic checks.
 
## Checks 101 Labs

We're going to write a few checks that monitor system resource usage (CPU/load, disk, RAM)

* Write a check that checks the [load on the system](https://github.com/sensu-plugins/sensu-plugins-load-checks)
* Write a check that checks [memory on the system](https://github.com/sensu-plugins/sensu-plugins-memory-checks)
* Write a check that checks [CPU utilization on the system](https://github.com/sensu-plugins/sensu-plugins-cpu-checks)