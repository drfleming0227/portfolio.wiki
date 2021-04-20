# XX description

The crawler shortens a link and we have not seen it before and a job gets pushed into a SimpleQueue on info-01.ec2.bitly.net.

QueueReaders on server groups info-07 through info-12 consume <what>? on info-01's queue and fire off crawl events from a tornado app. The crawler grabs metadata from the page and stores the data in MongoDB instances on server groups info-01 through info-06.

The application handles sharding of the MongoDB instances and they are totally stand alone. Memcache sits in front of the MongoDB instances on info-01 through info-06 servers


After install.sh is run, 

To start and run a queue reader:

```bash
fab ec2:info-?? setup_daemontools:queuereader_info_api,environment=gc4
```

## Reference

| Server groups | Description |
| :---------------- | :------------- |
| info-01 through info-06 | <ul><li>MongoDB</li><li>Memcached</li><li>Nginx</li><li>Tornado<ul><li>info_api</li><li>archive proxy</li></ul></li></ul> |
| info-07 through info-12 | 
- QueueReaders
- Nginx
- Tornado Spinning up new queue reader servers


info-01:
SimpleQueue http://newmon.bitly.net/munin/ec2.bitly.net/info_api/info-01.gc4.bitly.net/simplequeue.html

pubsub tornado instance

### Data stores

a pubsub that it writes to when it finishes a crawl http://newmon.bitly.net/munin/ec2.bitly.net/info_api/info-01.ec2.bitly.net/pubsub_messages_127_0_0_1_8096.html

MongoDB and memcached on info-01 through info-06. Stand-alone instances, sharded within the application

## Data sources

the info crawler is fed from the title queue on each app server http://newmon.bitly.net/munin/admin.bitly.net/frontend/a01.admin.bitly.net/simplequeue.html

info-01's SimpleQueue

### Application dependencies

info-01 is an SPOF. If the server goes down, the crawler stops because it has no queue to consume.

Other
VIP: info.ec2.bitly.net , Elastic LoadBalancer setup in Round Robin with info-01 through info-06

:::bash
# to spin up more crawlers on info-*.ec2.bitly.net run
# note: this is a cpu optimization task, and you might need to just spin up more info-* boxes.
$ fab info_api_readers setup_daemontools:queuereader_info_api,count=20,reset_count=True

