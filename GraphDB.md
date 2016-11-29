Graph databases give new ways of querying and visualizing your data. To help you with this, pyPaSWAS has the option to put alignments in a Neo4J graph database. Alignments are stored as a relationship between two sequences with the properties of the alignment, such as query coverage, added to the relationship. 

## Relationship

The relationship 'r' is labeled 'AlignsWith' and is directional: (a)-(r)->(b). The relationship has the following properties:

* seq_start, seq_end
* target_start, target_end
* score
* length
* relative_score
* base_score
* query_identity
* query_coverage

## Setting up the connection

In either the config file or through the command line the following options are available:

* hostname: database host name to connect to
* username: neo4j user name (usually 'neo4j')
* password: password
* target_node: name of target node 
* sequence_node: name of sequence node

## Running pyPaSWAS

To output the result to a graph database, use the _--outputformat=graph_ command line option (or change it in the config file).  

Neo4J only has one user, which complicates matter when adding alignments from several projects. To solve this, the name of the output is used as a prefix for the node names. For example _-o hs_ will create node names starting with 'hs_'. This prefix can then be used in database queries.