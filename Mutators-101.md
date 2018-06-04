## Mutators Basics

![mystique-change](https://i.stack.imgur.com/zS4n9.gif)

Mutators (not mutants) are a bit of a funky beast inside of Sensu. They are a Sensu building block that allows you to take data from a check and munge it so that another piece of software can read it. For example, let's take a look at the data that comes from two different checks to illustrate the concept

### Nagios Perfdata

### Graphite Plaintext

So in the two examples above, you can see that we've got checks that provide output in a certain format. Which brings us to the whole question of "why do I need a mutator?". The answer is, "You may not need a mutator." Allow me to elucidate. Let's say that your organization has standardized on using [Graphite][] as your choice of tooling for time series data, or dashboards. Since the Sensu Community has made the decision to standardize the output of all check plugins to Graphite Plaintext, you won't need a mutator. This is because since the data coming _out_ of a check is already in the Graphite Plaintext format and it's being sent to Graphite, the receiving end of the data already understands what your check output is.

Let's change the example. Let's say that your company is head over heels for [InfluxDB][]. They use it for visualizing and storing all of the company time series data, and that's all there will be. Well, the checks you've implemented in Sensu output data in Graphite Plaintext. How do you get the data into a format that InfluxDB can understand? Mutators!

![mutators-meme](https://imgflip.com/i/292zls)

