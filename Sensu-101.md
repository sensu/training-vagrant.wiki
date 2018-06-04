### Sensu Basics
* Just downloading Sensu won't make it work. It does require a minimal config (done via the script here in the repo) before it'll work.
* All of Sensu's configs live in `/etc/sensu/conf.d`. The main config is `/etc/sensu/config.json`.
  * Anything that ends in `.json` and is in `/etc/sensu/conf.d` will be loaded when Sensu starts. 
    * To keep things nice and neat, you may consider creating the following directories inside of `/etc/sensu/conf.d`
      * `checks` 
      * `filters` 
      * `mutators` 
      * `handlers`
* Sensu does require a `transport` mechanism (either Redis (NOT recommended for production), or RabbitMQ)
* A basic Sensu deployment is comprised of:
  * **Sensu server/api** - Does _**event scheduling**_ (if using pub/sub checks) and _**processing**_
  * **Sensu client** - Does _**event scheduling**_  (if using standalone checks) and _**event execution**_
  * **RabbitMQ** - Is the only supported _**transport**_ mechanism and is the "middleman" that Sensu clients and the Sensu server talk to in order to communicate with each other
  * **Redis** - Is the only supported _**datastore**_ mechanism and stores all of the result statuses, stashes, silences, and proxy client info