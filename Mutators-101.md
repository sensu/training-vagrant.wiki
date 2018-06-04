# Mutators Basics

![mystique-change](https://i.stack.imgur.com/zS4n9.gif)

Mutators (not mutants) are a bit of a funky beast inside of Sensu. They are a Sensu building block that allows you to take data from a check and munge it so that another piece of software can read it. For example, let's take a look at the data that comes from two different checks to illustrate the concept

### Nagios Perfdata

One of the great things about Sensu is that you can use/reuse your existing Nagios checks (if you're familiar with and are already using Nagios) as checks inside of Sensu. So let's take a look at what the output of one of those checks might be:

```shell
[root@sensu-up-and-running-01 checks]# /usr/lib64/nagios/plugins/check_disk -w 90 -c 95
DISK OK - free space: / 39782 MB (94.83% inode=100%); /home 20445 MB (99.84% inode=100%); /boot 830 MB (81.92% inode=100%); /vagrant 296001 MB (62.77% inode=100%);| /=2165MB;41857;41852;0;41947 /home=32MB;20387;20382;0;20477 /boot=183MB;924;919;0;1014 /vagrant=175519MB;471430;471425;0;471520
```

So that's quite a bit. But as you can see, its ouput follows a predictable format known as [Nagios Perfdata][1]. While great for Nagios instances, it's not so great for other tools, like Graphite, or InfluxDB. 

### Graphite Plaintext

Graphite's data looks a bit difference than Nagios'. Let's take a quick gander at it:

```shell
[root@sensu-up-and-running-01 checks]# /opt/sensu/embedded/bin/metrics-disk-usage.rb
sensu-up-and-running-01.disk_usage.root.used 2166 1528150372
sensu-up-and-running-01.disk_usage.root.avail 39783 1528150372
sensu-up-and-running-01.disk_usage.root.used_percentage 6 1528150372
sensu-up-and-running-01.disk_usage.root.dev.used 0 1528150372
sensu-up-and-running-01.disk_usage.root.dev.avail 486 1528150372
sensu-up-and-running-01.disk_usage.root.dev.used_percentage 0 1528150372
sensu-up-and-running-01.disk_usage.root.run.used 7 1528150372
sensu-up-and-running-01.disk_usage.root.run.avail 490 1528150372
sensu-up-and-running-01.disk_usage.root.run.used_percentage 2 1528150372
sensu-up-and-running-01.disk_usage.root.home.used 33 1528150372
sensu-up-and-running-01.disk_usage.root.home.avail 20446 1528150372
sensu-up-and-running-01.disk_usage.root.home.used_percentage 1 1528150372
sensu-up-and-running-01.disk_usage.root.boot.used 184 1528150372
sensu-up-and-running-01.disk_usage.root.boot.avail 831 1528150372
sensu-up-and-running-01.disk_usage.root.boot.used_percentage 19 1528150372
sensu-up-and-running-01.disk_usage.root.vagrant.used 175523 1528150372
sensu-up-and-running-01.disk_usage.root.vagrant.avail 295998 1528150372
sensu-up-and-running-01.disk_usage.root.vagrant.used_percentage 38 1528150372
```

You can see we get a number of metrics from the command above, namely the amount of used, available, and percentage of disk space used on a system. 

So in the two examples above, you can see that we've got checks that provide output in a certain format. Which brings us to the whole question of "why do I need a mutator?". The answer is, "You may not need a mutator." Allow me to elucidate. Let's say that your organization has standardized on using [Graphite][2] as your choice of tooling for time series data, or dashboards. Since the Sensu Community has made the decision to standardize the output of all check plugins to Graphite Plaintext, you won't need a mutator. This is because since the data coming _out_ of a check is already in the Graphite Plaintext format and it's being sent to Graphite, the receiving end of the data already understands what your check output is.

Let's change the example. Let's say that your company is head over heels for [InfluxDB][3]. They use it for visualizing and storing all of the company time series data, and that's all there will be. Well, the checks you've implemented in Sensu output data in Graphite Plaintext. How do you get the data into a format that InfluxDB can understand? Mutators!

![mutators-meme](https://imgflip.com/i/292zls.jpg)



<!-- LINKS -->
[1]: https://nagios-plugins.org/doc/guidelines.html#AEN200
[2]: https://graphiteapp.org/
[3]: http://influxdata.com
[4]:
[5]: