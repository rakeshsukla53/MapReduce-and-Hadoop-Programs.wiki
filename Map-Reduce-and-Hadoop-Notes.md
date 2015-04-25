Welcome to the MapReduce-and-Hadoop-Programs wiki!

I will be writing down all the concepts of Hadoop and MapReduce

1 - Big Data is a very broad term and it actually means a very big data sets. 
Big data is a broad term for data sets so large or complex that traditional data processing applications are inadequate. Challenges include analysis, capture, curation, search, sharing, storage, transfer, visualization, and information privacy. The term often refers simply to the use of predictive analytics or other certain advanced methods to extract value from data, and seldom to a particular size of data set

2- **Why the traditional features are failing**. Relational database management systems and desktop statistics and visualization packages often have difficulty handling big data. The work instead requires "massively parallel software running on tens, hundreds, or even thousands of servers".[12] What is considered "big data" varies depending on the capabilities of the users and their tools, and expanding capabilities make Big Data a moving target. 

3- Let's take this example <https://www.pinterest.com/pin/429953095652375710/> this is a weblog from the netflix server. You can see from where the request is coming and how to process it. You could also see how the process this data and get some really cool insights about it. Just think of phone data, website logs , medicine. Any kind of datasets which you can found and you can analyze it.

**Extremely Important** : How will you consider this data is a big data? How will you consider big data is a very subjective thing. Generally we have a data sets which cannot be processed in a single machine is called as big data.
**What are the challenges faced by Big Data** : Sometimes the data is created fast and data is coming from so many different sources that it becomes really difficult to first convert into a particular form and analyze. Data is unstructured and semi structured which is also a challenge. 

Hadoop: 

1- HDFS - Hadoop distribtuted file system is where we will store all the data. All these data are stored in clusters 

2- Process with MapReduce -- We will process data with map reduce 

3- Hadoop Ecosystem < https://www.pinterest.com/pin/429953095652376368/> 

Not everyone knows programming so in Pig and Hive you can write SQL type queries to analyze the data. MR in the figure refers to MapReduce and the SQL queries gets converted to the Map reduce type programs and which can be used to access the HDFS server and process the data.

4- **Which is your three big dimensions of Big Data ?**
- Velocity( The speed at which the data you are generating ) 
- Volume (The volume of the data)
- Variety (Variety of the data)

5- Some of the important property of Big Data Hadoop <https://www.pinterest.com/pin/429953095652377040/>

6- One of the coolest thing about Hadoop is that you can store any kind of data here. It can be XML, JSON or anything.

HDFS - This is called as Hadoop Distributed File System

If you wondering how the files get saved on HDFS is shown in this figure <https://www.pinterest.com/pin/429953095652377120/>. It is initially divided into multiple chunks and then we map it into the cluster.

If one of our nodes fail in the cluster then we will be missing a lot of data. **that is why Hadoop replicates three times whatever is saved on the nodes so that we cannot miss the data**

7- Okay there is namenode in the hadoop cluster which takes care of all such things but what if the namenode fails? <https://www.pinterest.com/pin/429953095652377210/> in this image you can see if the namenode fails data cannot be accessed again.

8- There cannot be a single point of failure as in the Namenode so there are various techniques to do that. Single point of failure is not a option 

<https://www.pinterest.com/pin/429953095652377270/> this is how namenode failure is handled now.

9- **Hadoop virtual VM instruction** <https://docs.google.com/document/d/1v0zGBZ6EHap-Smsr3x3sGGpDW-54m82kDpPKC2M6uiY/edit> 

10- **Hadoop commands** <http://hortonworks.com/hadoop-tutorial/using-commandline-manage-files-hdfs/>

MAPREDUCE:

Mapreduce is fairly a simple process <https://www.pinterest.com/pin/429953095652377367/> You could see the image for quick understanding.

Mapreduce quick understanding <https://www.pinterest.com/pin/429953095652377385/>

How to run the map reduce job on the hadoop cluster. **The commands to run it is**

**RUNNING A MAPREDUCE JOB WITH THE VM ALIAS**

# hs {mapper script} {reducer script} {input_file} {output directory}

**The hadoop commands to run the file**
<https://www.pinterest.com/pin/429953095652377445/>

If you want to transfer the files back and forth from the MapReduce <https://docs.google.com/document/u/0/d/1MZ_rNxJhR4HCU1qJ2-w7xlk2MTHVqa9lnl_uj-zRkzk/pub> 

**Some of the property of Hadoop**
1- HDFS replicates data for reliability
2- It replicates three times
3- To store 100tb of data you would need 300tb of data of raw disk space.
4- If any of the cluster fails then hadoop will automatically replicate any blocks which were stored on that node.
5- # **Namenode is an important node in the whole cluster so failure of this block will result in complete failure so some precautions need to be taken** 
 - Configure the namenode to store its metadata in a second location using NFS
 - Configure a Standby Namenode
 - Make sure the namenode node is running on high end hardware

6- The hadoop block size is always set to default to 64MB because huge number of blocks will certainly put a lot of burden on the namenode and then there will too many mapper functions to process each block.

7- What's the relationship between mapper and reducer function <https://www.pinterest.com/pin/429953095652380908/> 

8- Hadoop streaming allows to write your mapper and reducer function in any language.

9- ** how to pass the values to the mapper and reducer function. Sort is used 
https://www.pinterest.com/pin/429953095652381219/ ** It is always a good habit to first test the data on the command line and then we can pass through reduce

Before passing the values to the function **head -50 purchase.txt > testfile.txt**

10 - **COMMAND TO USE** --> hs mapper.py reducer.py input output

**VERY IMPORTANT -- before running the hadoop command you need to put the mapper and reducer function in the HDFS folder and only after that you can use the mapper and reducer function**

hadoop fs -put purchase.txt **it will the file into the hdfs cluster**
hadoop fs -ls (this command is used to check how many files are there in the hdfs cluster)

<https://www.pinterest.com/pin/429953095652382311/> **the commands if you want to navigate the input folder

hadoop fs -cat output1/part-00000 | less **if you want to view the contents of the file**(it is the hadoop command)

input - it is name of the input directory
output - where the file will be saved after the output directory

11 - Hadoop job tracker 50030(port)

12 - Hadoop automatically sort and shuffle the data before sending it to the reducer function. 

**head -50 purchase.txt | ./mapper.py | sort | /.reducer.py** we don't have to write any sorting command in the reducer function.

13- ## It is extremely important to note down the key because suppose the question is what for the highest individual sale for each separate store ..so here the the **KEY WILL BE STORE AND ITEM BOTH**. 

14 - head -100 purchase.txt | ./mapper.py | sort | ./reducer.py 

15- 

























