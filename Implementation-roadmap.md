#Architecture for Grapherl

##Terminology
- **Metric**   : refers to set of points collected for a patricular activity
eg. cpu usage metric.
- **datapoint** : refers to `{key, value}` pair belonging to particular metric
where key is generally timestamp.
- **precision** : referes to the minimum difference between 2 given consecutive
points. eg. precision of 1 sec.

##graph_web (Webapp)

###implementation essentials
- probably cowboy based webapp which will communicate with graph_map on
a predefined port. This will allow users to swap the webapp with their
custom version of django/rails app that talks to graph_mp app on that port.
- on client side d3.js maybe used to generate graphs (need to explore more
options to compare and contrast).
- client requesting for a graph must specify the granularity of the metric it
wants to receive along with specifying the metric name.

##graph_map (Grapherl Metric Aggregater Processor):
- modules: graph_map.app.src, graph_map_app.erl, graph_map_sup.erl, graph_map_router.erl,
graph_map.erl 
- graph_map_router: tcp server that listens for metric requests from the webapp
and routes it to corresponding graph_map gen_server.
- graph_map: is a gen_server process that spawns worker processes which aggregate
the requested metric. The metric collected is cached for further requests.
A graph_map process will be spawned by graph_map_sup on the first incoming request
for a particular metric.

##graph_db (Grapherl DataBase)
- modules: graph_db.app.src, graph_db_app.erl, graph_db_sup.erl,
graph_db_router.erl, gen_cache.erl, gen_db.erl, graph_db.erl
- configuration
  - MAX_MP: allow user to specify an upper limit on number of metric points cached.
  - TIME_INVERVAL/DATA_INTERVAL: time/data point interval after which cache
    is dumped into database.
  - DB_CHUNK (none/day/week/month) : the metric can be stored in small chucks i.e.
    metric points will be stored in one particular database for particular time
    period after which a new db will be created. DB_CHUNK specifies the time period
    after which a new db will be created. Value for DB_CHUNK should be decided
    based on the frequency of metric points received. NOTE: when retrieving
    data multiple process will be spawned each retrieving a chuck, so DB_CHUNK
    should be chosen wisely.
 
- graph_db_router: gen_udp server that receives the data and casts it to the
corresponding databse api module (which is module using gen_db behaviour). For
scalability we can have mulitple routers, it is up to the admin to start a router
and configure the clients to send data to the new router.

- gen_cache: behaviour module of implementing ram caching of incoming metric
points.

- graph_ETS: gen_cache module for caching using ETS.

- gen_db : this is a behaviour module based on gen_server. It specifies
database api functions as callbacks. Internally it caches received data into an
ETS table (using graph_ETS) and on timeout dumps the table into database. ETS
caching is required because we would receive enormous amount of data points every
minute, since disk I/O can be slow we need to cache these points and write them in chunks.
Since it based of the gen_server user can store details of their database
inside "State" which will passed as default argument to each callback.
Furthermore, any request for data retrieval by the webapp will served by a
gen_db module which will return latest data by combining ETS cache and data
from database itself, hence providing the latest data.
>NOTE: The number of ETS tables per erlang node is limited to ~1500

- graph_levelDB: gen_db module that stores data into the levelDB.


### Possible Future Extensions
#### **Clustering**
- Multiple nodes can be attached to from a cluster which can managed using
pool lib. graph_db/graph_map app will spawn process on these nodes for load
distribution, scaling and redundancy.
- Multiple gen_db or graph_map worker processes can spawned on these nodes and
these processes can be managed using process groups (pg2 lib).
    - module (graph_db_pm) : process manager gen_server used to manage these
      multiple gen_db instances.


## ejabberd module for stats aggregation
Following data point format and its details are just a proposal not the
final format. Any suggestions are welcomed.

- data point format : [{mid, MetricId}, {mp, {TimeStamp, Value}}]
    - MetricId (mid) may be of the format : `[{mn, metric_name}, {cn, client_name}, {t, u|m|b}]`
    - acronyms :
        - mp : metric point
        - mn : metric name
        - cn : client name
        - t  : type (specifies the forwarding strategy for the metric point)

    eg. `[{lid, [{ln, cpu_usage}, {cn, www.server01.com}, {t,u}]}, {mp, [{TimeStamp, 1.01}]}]`

    **u** : unicast, will send the data point to the corresponding gen_db
    process

    **m** : multicast, multiple gen_db servers may be storing parts of the
    metirc. so using ***m*** in the PATH will indicate the graph_db_router to
    forward the data to particular gen_db based on certain rules.  (the is left for
    future extension)

    **b** : braodcast, forwards the received data point to all the gen_db
    process that are registered under the property `{p,l {metric_name}}`. This
    is to be used when user want to have redundancy.
