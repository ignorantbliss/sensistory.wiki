You can configure your Sensistory server through the .conf file. 

A sample is included in **sharding.conf**

The configuration file is a simple INI-style file containing options.

***

[STORAGE] \
#Path to store time-series data \
path=*storage path*

#Time between shards \
shardtime=*number of seconds per shard - suggest 86400*

[COMPRESSION] \
#Enable data compression \
enabled=*1 = enable compression, 0 = disable compression (1)* 

#Default Threshold \
threshold=*default compression threshold (0.001)*

[AUTOCREATE] \
enabled=*1 = enable auto-create, 0 = disable auto-create (0)* \
minimum=*default channel minimum (0)* \
maximum=*default channel maximum (100)* \
units=*default channel measurement units ()* \
options=*default channel option value*

[REST] \
#Specifies the port that the HTTP REST endpoint is hosted on \
port=*default IP port (80)*

#The IP address to listen on (0.0.0.0 for all interfaces) \
ip=*default IP address (0.0.0.0)*

#The number of threads to make available \
threads=*default number of threads for the REST interface (2)*

[LOG] \
target=*location of the log file* \
level=*log output level (1)*
