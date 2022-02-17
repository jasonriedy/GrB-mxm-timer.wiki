## Making ##
1. clone the repository: `git clone git@github.com:jasonriedy/GrB-mxm-timer.git`
2. cd to GrB-mxm-timer directory: `cd GrB-mxm-timer`
3. compile el-generator: `make el-generator`
  
#### Note #### 
If you get the message `/bin/sh: gengetopt: command not found`, you will need to do the following: 
1. `touch el-generator-cmdline.c`
2. `touch cmdline.c` 
3. `make el-generator` 

#### Note #### 
If you get the message `/usr/bin/ld: cannot find -lgraphblas`, you will need to do the following:   
1. remove `-lgraphblas` from LDLIBS in the Makefile (https://github.com/jasonriedy/GrB-mxm-timer/blob/bef3122b19b9f32eeca87ff7d78b5f6ace6408e9/Makefile#L7) (change `LDLIBS ?= -lgraphblas` to `LDLIBS ?= `)
2. `make el-generator` 

## Running ##
1. run `./el-generator --help` to see all the parameters 
```
Usage: el-generator [OPTION]...

Generates an edge list dump.

  -h, --help                Print help and exit
  -V, --version             Print version and exit
  -s, --scale=INT           Scale (log2 # vertices in A)  (default=`16')
  -e, --edgefactor=INT      Edge factor, so # edges = ef * 2^scale
                              (default=`8')
  -A, --A=FLOAT             R-MAT upper left quadrant probability
                              (default=`0.55')
  -B, --B=FLOAT             R-MAT upper right & lower left quadrant probability
                              (default=`0.1')
  -N, --noisefact=FLOAT     Noise factor on each recursion  (default=`0.1')
  -T, --tree                Generate a random spanning tree to join all
                              components  (default=off)

  -f, --filename=STRING     Filename for the edge list, - for stdout
  -b, --binary              File is in binary format  (default=off)
      --neo4j               Output the CSV Neo4J expects  (default=off)

      --NE-chunk-size=LONG  Number of edges to generate in a chunk.
                              (default=`1048576')
      --verbose[=INT]       Provide status updates via stdout.  (default=`1')
```
2. choose the correct parameters and run (see examples below) 
#### Note: For our beedrill benchmarks, we run with `-A 0.57 -B 0.19 -e 16` ####
#### Notes on Chunk Size #### 
1. The maximum chunk size = number of edges = edge_factor * 2^scale
2. So for scale 31, that is 16 * 2^31 = 34359738368 
3. The larger the chunk size, the faster the generation, but you must have room in memory for the chunk. 

## Time/Memory Expectations ## 
1. In general, the size of the output file and the time it takes to generate the file will double with each +1 to the scale. For example, the file size of a scale 5 csv output file (e=16) is 5.1K, and the file size of a scale 6 csv output file (e = 16) is 11K. 
2. The scale 31 graphs are about 800G each (with e = 16). 
3. On hawksbill (notebook.crnch.gatech.edu), the scale 31 csv took 4 hours and 19 mins to generate, and the binary took 2 hours and 19 mins to generate.

## Examples ## 
1. `./el-generator -A 0.57 -B 0.19 -e 16 -s 31 -f scale31.csv --NE-chunk-size 34359738368 --neo4j`
2. `./el-generator -A 0.57 -B 0.19 -e 16 -s 5 -f scale5.csv --NE-chunk-size 512 --neo4j`
3. `./el-generator -A 0.57 -B 0.19 -e 16 -s 31 -f scale31.binary --NE-chunk-size 34359738368 -b`
4. `./el-generator -A 0.57 -B 0.19 -e 16 -s 5 -f scale5.binary --NE-chunk-size 512 -b` 

## Output Format ## 
1. csv (`--neo4j`) format (first 10 lines) 
```
:TYPE,:START_ID,:END_ID
EDGE,20,20
EDGE,5,21
EDGE,11,7
EDGE,19,22
EDGE,10,15
EDGE,10,3
EDGE,1,18
EDGE,0,0
EDGE,20,31
```
2. binary (`-b`)format: 8 byte tag (`genedges`) and then the subsequent 8 bytes are the first src, next 8 bytes are the first dst, and the next 8 bytes are the first weight. This src, dst, weight pattern repeats every 24 bytes.  

3. default format: src dst weight 
```
20      20      143
5       21      238
11      7       105
19      22      148
10      15      191
10      3       64
1       18      89
0       0       242
20      31      216
5       2       132
```