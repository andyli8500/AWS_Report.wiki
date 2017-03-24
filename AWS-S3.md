# AWS S3
[[Elastic Load Balancing (ELB)]]
## Elastic Load Balancing (ELB)
A classic Elastic Load Balancer routes each request independently to the registered instance with lowest load.
The session information can be accessed in the `/var/lib/php/sessions` of each instance.

### ELB Sticky Session
The sticky session binds a user session to a particular instance which ensures all the requests from the user during the session are sent to the same instance.

The sticky session period can be signed to determine how long the load balancer should consistently route the requests to the same instance. This period is normally set to the same duration of the application session time (or timeouts). Otherwise, it can be created on your own.