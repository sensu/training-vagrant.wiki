# Filter Basics 

No one likes getting woken up at 3am over an alert that turns out has nothing to do with them, or over a known issue. This is where Sensus filters come in. Filters are designed so that teams (or individuals) don't suffer through alert fatigue and only receive meaningful and actionable alerts. Let's take a look at filters, the second building block in a Sensu deployment.

```json
{
  "filters": {
    "production": {
      "attributes": {
        "client": {
          "environment": "production"
        }
      },
      "negate": false
    }
  }
}
```

The example above is a fairly basic filter. At its most basic, a filter definition consists of:

* An opening `filters` block
* The name of the filter (`production` in this case)
* An `attributes` attribute that specifies what we'll be filtering against

That's it, and those three elements are the basis for any filter that you'll deploy with Sensu. There are all sorts of things you can do when it comes to filters. Want to be notified only during business days? You can do that. Want to only be notified during a certain time range? Yup, you can do that with filters as well. What about being notified only for certain hosts where the name is a given value? You betcha! We're not going to cover all of that stuff in `Filters 101`, but we'll go over some of that in the 201 or 301 articles. 

## Writing Your First Filter

So what can we do for a 101 filter? In our case, we're going to write a filter that only notifies us in the event of a check being in a `non-OK` state. "But wait...why do we need that" you may say. "I thought that Sensu only notifies me in the event of check being in a `non-OK` state anyway." Well, it will do that. It will also notify you in the event that a check has been resolved. For the purpose of this article, we don't want to know about the resolves, we only want to know about the errors (although in a production scenario, you may want the resolves ¯\_(ツ)_/¯ ).

So let's get cranking. Take a moment and _**write out**_ the following filter definition. For the sake of our 101 article, let's make sure that it lives at `/etc/sensu/conf.d/filters/filter_resolve.json`. By the time you're done, it should look like:

```json
{
  "filters": {
    "filter_resolve": {
      "negate": false,
      "attributes": {
        "occurrences": "eval: value == 1 || ':::action:::' == 'resolve'"
      }
    }
  }
}
```

Woot! You've done it! Congratulations. Now, for that filter to take effect _**you must restart the sensu-server process**_. Don't forget that. Every time a change is made, you have to restart the server process (the caveat here being that if you're doing a standalone check, you restart the client process). Do you feel the burn yet?

![typing-furiously](https://media1.tenor.com/images/c517504fcfed1909b215aa0e38e92b6f/tenor.gif?itemid=3512096)

## Filter 101 Labs

We're going to write a couple of more filters for our environment:

* Write a filter that only alerts you during 9am-5pm hours
* Write a filter that only alerts you on Tuesdays
* Write a filter that only alerts you for clients whose environment is set to "prod"

As a hint, you can find examples for the above over at the [Sensu Docs Site][1]

<!-- LINKS -->
[1]: https://docs.sensu.io/sensu-core/latest/reference/filters
