
# Explained




# Examples

## No index, full scan
```
gremlin> g.V().has('myId', 24334).profile()
==>Traversal Metrics
Step                                                               Count  Traversers       Time (ms)    % Dur
=============================================================================================================
JanusGraphStep([],[myId.eq(24334)])                                                    348148.150   100.00
    \_condition=(myId = 24334)
    \_isFitted=false
    \_query=[]
    \_orders=[]
    \_isOrdered=true
  optimization                                                                                 9.433
  scan                                                                                         0.000
    \_condition=VERTEX
    \_query=[]
    \_fullscan=true
                                            >TOTAL                     -           -      348148.150        -
```

**NOTE** In the absence of an index, JanusGraph will default to a full graph scan in order to retrieve the desired list of vertices. While this produces the correct result set, the graph scan can be very inefficient and lead to poor overall system performance in a production environment. Enable the `force-index` configuration option in production deployments of JanusGraph to prohibit graph scans.

```
05:43:50 WARN  org.janusgraph.graphdb.transaction.StandardJanusGraphTx  - 
  Query requires iterating over all vertices [(meterId = 24334)]. For better performance, use indexes
```

## Composite: Label, Key
**Index**
```
mgmt.buildIndex('myLabel.myId', Vertex.class).addKey(mgmt.getPropertyKey('myId')).
  indexOnly(mgmt.getVertexLabel('myLabel')).buildCompositeIndex();

```
**Query**
```
gremlin> g.V().has('myLabel','myId', 707).profile()
==>Traversal Metrics
Step                                                               Count  Traversers       Time (ms)    % Dur
=============================================================================================================
JanusGraphStep([],[~label.eq(myLabel), ...                     1           1          17.677   100.00
    \_condition=(~label = myLabel AND myId = 707)
    \_isFitted=true
    \_query=multiKSQ[1]@2147483647
    \_index=myLabel.myId
    \_orders=[]
    \_isOrdered=true
  optimization                                                                                15.282
  backend-query                                                        1                       1.152
    \_query=myLabel.myId:multiKSQ[1]@2147483647
                                            >TOTAL                     -           -          17.677        -
```

## Mixed: Range Query
**Index**
```
mgmt.buildIndex('myLabel.myId.mixed', Vertex.class).addKey(mgmt.getPropertyKey('myId')).
  indexOnly(mgmt.getVertexLabel('myLabel')).buildMixedIndex("search");

```
**Query**
```
gremlin> g.V().has('myLabel','myId', lt(707)).profile()
==>Traversal Metrics
Step                                                               Count  Traversers       Time (ms)    % Dur
=============================================================================================================
JanusGraphStep([],[~label.eq(myLabel), ...                    50          50         133.145   100.00
    \_condition=(~label = myLabel AND myId < 707)
    \_isFitted=true
    \_query=[(myId < 707)]:myLabel.myId.mixed
    \_index=myLabel.myId.mixed
    \_orders=[]
    \_isOrdered=true
    \_index_impl=search
  optimization                                                                                 1.254
  backend-query                                                       50                     131.942
    \_query=myLabel.myId.mixed:[(myId < 707)]:myLabel.myId.mix
            ed
                                            >TOTAL                     -           -         133.145        -
```

