# Big Data Analytics — Lab Exam Study Guide
### Complete revision notes: Aim · Algorithm · Program · Output · Result

> **How to use this:** Each experiment is written in exam-answer order. The **Aim** and **Result** should be written almost word-for-word in your record. The **📌 Understand This** boxes are for you, not the paper — read them once and the viva becomes easy. Skip to the **Last-Minute Cheat Sheet** at the end if you're short on time.

---

## Contents

| # | Experiment | Topic |
|---|---|---|
| 1 | Exp 1 | Installing Hadoop, modes, startup scripts, config files |
| 2 | Exp 2 | HDFS file management tasks |
| 3 | 2A | Loading CSV, JSON & Database table into Hadoop |
| 4 | 2B | MapReduce — Word Count |
| 5 | 2C | MapReduce — Matrix Multiplication |
| 6 | 2D | Spark MLlib — Linear Regression |
| 7 | 2E | Spark MLlib — K-Means Clustering |
| 8 | 2F | Spark MLlib — Random Forest Classifier |
| 9 | 3A | Pig Latin scripts on HDFS |
| 10 | 3B | Apache Kafka — Streaming data processing |
| 11 | 4A | Connecting MongoDB with Power BI |
| 12 | 4B | Basic visualizations in Power BI |
| 13 | 5A | Tableau — Visualization & Dashboard |
| 14 | 5B | Tableau Analytics, Forecasting, Embedding & Apache Superset |
| — | ⚡ | **Last-Minute Cheat Sheet** |

---
---

# EXPERIMENT 1
## Downloading and Installing Hadoop; Understanding Different Hadoop Modes, Startup Scripts and Configuration Files

### AIM

To download and install Hadoop, and to understand the different Hadoop modes, startup scripts and configuration files.

### ALGORITHM

1. Install the prerequisites — VirtualBox (for Linux), an operating system (Ubuntu / CentOS / Windows), and Java 8 JDK.
2. Download the latest stable Hadoop release and extract it.
3. Configure the four core XML configuration files — `core-site.xml`, `mapred-site.xml`, `hdfs-site.xml` and `yarn-site.xml`.
4. Set the `JAVA_HOME` path inside `hadoop-env.cmd` (or `hadoop-env.sh` on Linux).
5. Create the `data`, `namenode` and `datanode` directories.
6. Replace the `bin` folder with the platform-specific `winutils` binaries (Windows only).
7. Format the NameNode.
8. Start the Hadoop daemons using the startup scripts.
9. Verify that all daemons are running using `jps` and the web UIs.

### PROGRAM

**Step 1: Install Java**

Download the JDK from `https://www.oracle.com/java/technologies/downloads/`, extract and install it into `C:\Java`, then verify:

```
javac -version
```

**Step 2: Download Hadoop**

Download from `https://hadoop.apache.org/releases.html` and extract to `C:\Hadoop`.

**Step 3: Configuration files**

Edit `C:/Hadoop-3.3.0/etc/hadoop/core-site.xml`:

```xml
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://localhost:9000</value>
  </property>
</configuration>
```

Rename `mapred-site.xml.template` to `mapred-site.xml` and edit it:

```xml
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```

Create the folders:
- `data` under `C:\Hadoop-3.3.0`
- `datanode` under `C:\Hadoop-3.3.0\data`
- `namenode` under `C:\Hadoop-3.3.0\data`

Edit `hdfs-site.xml`:

```xml
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>/hadoop-3.3.0/data/namenode</value>
  </property>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>/hadoop-3.3.0/data/datanode</value>
  </property>
</configuration>
```

Edit `yarn-site.xml`:

```xml
<configuration>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
  <property>
    <name>yarn.nodemanager.auxservices.mapreduce.shuffle.class</name>
    <value>org.apache.hadoop.mapred.ShuffleHandler</value>
  </property>
</configuration>
```

Edit `hadoop-env.cmd` — replace `set JAVA_HOME=%JAVA_HOME%` with:

```
set JAVA_HOME=C:\Java
```

**Step 4: Replace the bin folder**

Download the Hadoop configuration / winutils package:
- `https://github.com/brainmentorspvtltd/BigData_RDE/blob/master/Hadoop%20Configuration.zip`
- or (for Hadoop 3) `https://github.com/cdarlint/winutils`

Copy the `bin` folder and replace the existing `C:\Hadoop-3.3.0\bin`.

**Step 5: Format the NameNode**

```
hdfs namenode -format
```

**Step 6: Start the daemons**

Change directory to `C:\Hadoop-3.3.0\sbin`, then:

```
start-all.cmd
```

Or start them individually:

```
start-dfs.cmd     :: starts NameNode and DataNode
start-yarn.cmd    :: starts ResourceManager and NodeManager
```

### OUTPUT

These processes must be running:

```
Hadoop Namenode
Hadoop Datanode
YARN Resource Manager
YARN Node Manager
```

Web interfaces:

| URL | Shows |
|---|---|
| `http://localhost:9870` | NameNode / HDFS overview |
| `http://localhost:8088` | YARN ResourceManager (jobs) |

### RESULT

Thus Hadoop was successfully downloaded, installed and configured, and the different Hadoop modes, startup scripts and configuration files were understood and verified.

---

### 📌 Understand This

**The four configuration files — remember one line each:**

| File | Purpose | Key property |
|---|---|---|
| `core-site.xml` | Where HDFS lives (the default filesystem URI) | `fs.defaultFS` |
| `hdfs-site.xml` | How HDFS stores data — replication + directories | `dfs.replication` |
| `mapred-site.xml` | Which framework runs MapReduce jobs | `mapreduce.framework.name` |
| `yarn-site.xml` | Resource management / shuffle service | `yarn.nodemanager.aux-services` |

**The three Hadoop modes — this is the most-asked viva question:**

| Mode | Daemons | HDFS used? | Used for |
|---|---|---|---|
| **Standalone (Local)** | None — runs in a single JVM | No, uses local filesystem | Debugging, default mode |
| **Pseudo-distributed** | All daemons run, but on **one machine** | Yes, replication = 1 | Learning, lab work — **this is what you're using** |
| **Fully-distributed** | Daemons spread over a **cluster** of machines | Yes, replication = 3 (typical) | Production |

**Why format the NameNode?** The NameNode stores metadata (the file→block map). Formatting creates a fresh, empty metadata store. Do it **only once** — formatting again after loading data orphans your DataNode blocks.

**Why replication = 1?** You only have one machine. Hadoop's default is 3 copies for fault tolerance, but with a single DataNode there's nowhere to put copies 2 and 3.

### ⚡ Viva Q&A

**Q: What are the daemons in Hadoop?**
NameNode, DataNode, Secondary NameNode (HDFS side); ResourceManager, NodeManager (YARN side).

**Q: What is the role of the NameNode?**
It is the master node. It stores metadata — filenames, directory structure and which blocks live on which DataNode. It does *not* store the actual data.

**Q: What does the DataNode do?**
It is the slave node. It stores the actual data blocks and sends heartbeats + block reports to the NameNode.

**Q: What is `jps`?**
"Java Process Status" — a JDK tool that lists running Java processes. Used to confirm the Hadoop daemons started.

**Q: What is the default HDFS block size?**
128 MB in Hadoop 2.x and 3.x (64 MB in Hadoop 1.x).

**Q: What is the Secondary NameNode?**
Not a backup. It periodically merges the edit log with the fsimage to keep NameNode restarts fast — a checkpointing helper.

---
---

# EXPERIMENT 2
## Hadoop Implementation of File Management Tasks — Adding Files and Directories, Retrieving Files, Deleting Files

### AIM

To implement the following file management tasks in Hadoop:
- Adding files and directories
- Retrieving files
- Deleting files

### ALGORITHM

1. Start the Hadoop daemons.
2. Create directories in HDFS using `-mkdir`.
3. List the contents of a directory using `-ls`.
4. Upload files from the local filesystem to HDFS using `-put` / `-copyFromLocal`.
5. Download files from HDFS to the local filesystem using `-get` / `-copyToLocal`.
6. Display the contents of a file using `-cat`.
7. Copy and move files within HDFS using `-cp` and `-mv`.
8. Delete files and directories using `-rm` and `-rmr`.
9. Display the last lines of a file using `-tail` and the file size using `-du`.

### PROGRAM

**1. Create a directory in HDFS**

```
Usage:   hadoop fs -mkdir <paths>
Example: hadoop fs -mkdir /user/saurzcode/dir1 /user/saurzcode/dir2
```

**2. List the contents of a directory**

```
Usage:   hadoop fs -ls <args>
Example: hadoop fs -ls /user/saurzcode
```

**3. Upload a file into HDFS**

Copies a single source file, or multiple source files, from the local filesystem to HDFS.

```
Usage:   hadoop fs -put <localsrc> ... <HDFS dest path>
Example: hadoop fs -put /home/saurzcode/Samplefile.txt /user/saurzcode/dir3/
```

**4. Download a file from HDFS**

Copies files to the local filesystem.

```
Usage:   hadoop fs -get <hdfs src> <localdst>
Example: hadoop fs -get /user/saurzcode/dir3/Samplefile.txt /home/
```

**5. See the contents of a file** (same as the Unix `cat` command)

```
Usage:   hadoop fs -cat <path[filename]>
Example: hadoop fs -cat /user/saurzcode/dir1/abc.txt
```

**6. Copy a file from source to destination**

Multiple sources are allowed, in which case the destination must be a directory.

```
Usage:   hadoop fs -cp <source> <dest>
Example: hadoop fs -cp /user/saurzcode/dir1/abc.txt /user/saurzcode/dir2
```

**7. copyFromLocal**

Similar to `put`, except the source is restricted to a local file reference.

```
Usage:   hadoop fs -copyFromLocal <localsrc> URI
Example: hadoop fs -copyFromLocal /home/saurzcode/abc.txt /user/saurzcode/abc.txt
```

**8. copyToLocal**

Similar to `get`, except the destination is restricted to a local file reference.

```
Usage: hadoop fs -copyToLocal [-ignorecrc] [-crc] URI <localdst>
```

**9. Move a file from source to destination**

*Note: moving files across filesystems is not permitted.*

```
Usage:   hadoop fs -mv <src> <dest>
Example: hadoop fs -mv /user/saurzcode/dir1/abc.txt /user/saurzcode/dir2
```

**10. Remove a file or directory in HDFS**

Deletes a directory only when it is empty.

```
Usage:   hadoop fs -rm <arg>
Example: hadoop fs -rm /user/saurzcode/dir1/abc.txt
```

**11. Recursive version of delete**

```
Usage:   hadoop fs -rmr <arg>
Example: hadoop fs -rmr /user/saurzcode/
```

**12. Display the last few lines of a file** (similar to `tail` in Unix)

```
Usage:   hadoop fs -tail <path[filename]>
Example: hadoop fs -tail /user/saurzcode/dir1/abc.txt
```

**13. Display the aggregate length (size) of a file**

```
Usage:   hadoop fs -du <path>
Example: hadoop fs -du /user/saurzcode/dir1/abc.txt
```

### OUTPUT

```
$ hadoop fs -mkdir /user/saurzcode/dir1
$ hadoop fs -ls /user/saurzcode
Found 2 items
drwxr-xr-x   - hadoop supergroup  0 2026-06-20 11:15 /user/saurzcode/dir1
drwxr-xr-x   - hadoop supergroup  0 2026-06-20 11:15 /user/saurzcode/dir2

$ hadoop fs -put Samplefile.txt /user/saurzcode/dir3/
$ hadoop fs -cat /user/saurzcode/dir3/Samplefile.txt
Hello World Bye World
```

### RESULT

Thus, the Hadoop implementation of file management tasks — such as adding files and directories, retrieving files and deleting files — was executed successfully.

---

### 📌 Understand This

**`hadoop fs` vs `hdfs dfs`** — both work and do the same thing. `hadoop fs` is the older, generic form (works with any filesystem Hadoop supports); `hdfs dfs` is the newer HDFS-specific form. Your manual uses both — either is accepted.

**The pairs that confuse people:**

| Local → HDFS | HDFS → Local |
|---|---|
| `-put` (general) | `-get` (general) |
| `-copyFromLocal` (source must be local) | `-copyToLocal` (destination must be local) |

`put`/`get` are more flexible; `copyFromLocal`/`copyToLocal` are restricted versions. Functionally, for lab purposes, they're interchangeable.

**Why can't you edit a file in HDFS?** HDFS is **write-once, read-many**. You can create, append and delete, but not modify in place. That's why there is no `hadoop fs -edit`.

### ⚡ Viva Q&A

**Q: What is HDFS?**
Hadoop Distributed File System — a distributed, fault-tolerant filesystem that splits large files into blocks and replicates them across machines.

**Q: Difference between `-rm` and `-rmr`?**
`-rm` removes a file (or an empty directory); `-rmr` (or `-rm -r`) removes a directory and everything inside it, recursively.

**Q: What happens when you upload a file to HDFS?**
The file is split into blocks (128 MB default), each block is replicated (3 by default), the NameNode records where each block went, and the DataNodes store the blocks.

**Q: Can HDFS store small files efficiently?**
No. Each file's metadata occupies NameNode memory regardless of size, so millions of tiny files exhaust the NameNode. This is the "small files problem".

---
---

# EXPERIMENT 2A
## Loading Data from Various Sources into Hadoop (CSV, JSON and Database Table)

### AIM

To load data from different sources such as CSV files, JSON files and database tables into the Hadoop Distributed File System (HDFS) and verify successful storage for big data processing.

### ALGORITHM

1. Start Hadoop services.
2. Create an HDFS directory.
3. Load a CSV file into HDFS.
4. Load a JSON file into HDFS.
5. Import a database table into Hadoop using Sqoop.
6. Display the data to verify.

### PROGRAM

## Part A — Loading a CSV File into HDFS

**Step 1: Start Hadoop services**

```bash
start-dfs.sh
```

Check whether Hadoop is running:

```bash
jps
```

**Step 2: Create a sample CSV file**

```bash
nano student.csv
```

Enter the following data:

```
ID,Name,Department,Marks
101,Ravi,CSE,85
102,Priya,IT,91
103,Arun,ECE,78
104,Meena,CSE,88
```

Save the file.

**Step 3: Create an HDFS directory**

```bash
hdfs dfs -mkdir /input
hdfs dfs -ls /
```

**Step 4: Upload the CSV file**

```bash
hdfs dfs -put students.csv /input/
```

**Step 5: Verify the upload**

```bash
hdfs dfs -ls /input
```

**Step 6: View the CSV file**

```bash
hdfs dfs -cat /input/students.csv
```

**Output**

```
ID,Name,Department,Marks
101,Ravi,CSE,85
102,Priya,IT,91
103,Arun,ECE,78
104,Meena,CSE,88
```

## Part B — Loading a JSON File into HDFS

**Step 1: Create a JSON file**

```bash
nano employee.json
```

Enter:

```json
[
  {"id":1,"name":"John","salary":50000},
  {"id":2,"name":"Mary","salary":62000},
  {"id":3,"name":"David","salary":58000}
]
```

Save the file.

**Step 2: Upload the JSON file**

```bash
hdfs dfs -put employee.json /input/
```

**Step 3: Verify**

```bash
hdfs dfs -ls /input
```

Expected output:

```
employee.json
students.csv
```

**Step 4: Display the JSON file**

```bash
hdfs dfs -cat /input/employee.json
```

**Output**

```json
[
  {"id":1,"name":"John","salary":50000},
  {"id":2,"name":"Mary","salary":62000},
  {"id":3,"name":"David","salary":58000}
]
```

## Part C — Loading a Database Table into Hadoop Using Sqoop

**Step 1: Start MySQL**

```bash
sudo service mysql start
mysql -u root -p
```

**Step 2: Create the database**

```sql
CREATE DATABASE college;
USE college;
```

**Step 3: Create the table**

```sql
CREATE TABLE student(
  id INT,
  name VARCHAR(30),
  department VARCHAR(20),
  marks INT
);
```

**Step 4: Insert records**

```sql
INSERT INTO student VALUES
(101,'Ravi','CSE',85),
(102,'Priya','IT',91),
(103,'Arun','ECE',78),
(104,'Meena','CSE',88);

SELECT * FROM student;
```

Output:

```
+------+--------+------------+-------+
| id   | name   | department | marks |
+------+--------+------------+-------+
| 101  | Ravi   | CSE        |    85 |
| 102  | Priya  | IT         |    91 |
| 103  | Arun   | ECE        |    78 |
| 104  | Meena  | CSE        |    88 |
+------+--------+------------+-------+
```

Exit MySQL:

```sql
exit;
```

**Step 5: Check the Sqoop installation**

```bash
sqoop version
```

**Step 6: Import the database table into HDFS**

```bash
sqoop import \
--connect jdbc:mysql://localhost/college \
--username root \
--password root \
--table student \
--target-dir /sqoop/student \
--m 1
```

**Step 7: Verify the imported files**

```bash
hdfs dfs -ls /sqoop/student
```

**Step 8: View the imported data**

```bash
hdfs dfs -cat /sqoop/student/part-m-00000
```

### OUTPUT

```
101,Ravi,CSE,85
102,Priya,IT,91
103,Arun,ECE,78
104,Meena,CSE,88
```

### RESULT

Thus the data from multiple sources — namely CSV files, JSON files and a relational database table — was successfully loaded into the Hadoop Distributed File System (HDFS).

---

### 📌 Understand This

**The three sources, three methods:**

| Source | Method | Why |
|---|---|---|
| CSV file | `hdfs dfs -put` | It's already a file — just copy it in |
| JSON file | `hdfs dfs -put` | Same — HDFS doesn't care about format, it stores bytes |
| MySQL table | `sqoop import` | A table isn't a file; Sqoop connects over JDBC, reads rows and *writes* them as files in HDFS |

**Breaking down the Sqoop command — expect this in the viva:**

| Flag | Meaning |
|---|---|
| `--connect jdbc:mysql://localhost/college` | JDBC connection string: which DB server and which database |
| `--username root` / `--password root` | MySQL login credentials |
| `--table student` | Which table to import |
| `--target-dir /sqoop/student` | Where in **HDFS** to write the output |
| `--m 1` | Number of mappers = 1 (so you get exactly one output file) |

**Why is the output file called `part-m-00000`?**
- `part` → output part file
- `m` → produced by a **Mapper** (a reducer's output would be `part-r-00000`)
- `00000` → the index of that mapper

Since you set `--m 1`, there's only one mapper, so only `part-m-00000` exists. If you had set `--m 4`, you'd get `part-m-00000` through `part-m-00003`.

**Why `--m 1` matters:** With more than one mapper, Sqoop needs a **split-by column** (usually the primary key) so it can divide the rows among mappers. Your `student` table has no primary key, so a single mapper avoids the error.

### ⚡ Viva Q&A

**Q: What is Sqoop?**
"SQL-to-Hadoop" — a tool for bulk transfer of data between relational databases and Hadoop.

**Q: Sqoop import vs Sqoop export?**
`import` = RDBMS → HDFS. `export` = HDFS → RDBMS. Directions are named from Hadoop's point of view.

**Q: Does Sqoop use MapReduce?**
Yes — it generates a map-only MapReduce job. That's why the output files are `part-m-*` and why `--m` controls parallelism.

**Q: Why does HDFS accept both CSV and JSON without any conversion?**
HDFS is schema-less. It stores raw bytes in blocks and doesn't parse content. Interpretation happens later, in Hive/Pig/Spark.

---
---

# EXPERIMENT 2B
## Algorithms using MapReduce — Word Count

### AIM

To implement the Word Count program using the MapReduce framework and count the frequency of each word present in a given input file.

### ALGORITHM

1. Open the Linux terminal and start Hadoop services.
2. Create an input directory in HDFS.
3. Upload the input text file into the HDFS input directory.
4. Write the **Mapper** class to:
   - Read each line of the input file.
   - Split the line into individual words.
   - Generate key-value pairs as `(word, 1)`.
5. Write the **Reducer** class to:
   - Receive all values for the same word.
   - Add the counts of each word.
   - Generate the final output as `(word, frequency)`.
6. Compile the MapReduce program.
7. Create a JAR file containing the compiled classes.
8. Execute the MapReduce job using the Hadoop command.
9. Store the output in the HDFS output directory.
10. Display the output file to verify the word counts.

### PROGRAM

**Step 1: Format the filesystem**

```bash
bin/hdfs namenode -format
```

Press `Y` or `Yes` whenever prompted.

**Step 2: Run the daemons**

```bash
sbin/start-dfs.sh
sbin/start-yarn.sh
```

Check the web interface for the NameNode — by default available at `http://localhost:50070/`

**Step 3: Compiling WordCount.java**

Create a local repository where the `.java` files and input files can be stored:

```bash
mkdir ../tutorial01
gedit ../tutorial01/WordCount.java
```

Copy the following code into the file:

```java
import java.io.IOException;
import java.util.StringTokenizer;

import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.IntWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapreduce.Mapper;
import org.apache.hadoop.mapreduce.Reducer;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

public class WordCount {

  public static class TokenizerMapper
       extends Mapper<Object, Text, Text, IntWritable> {

    private final static IntWritable one = new IntWritable(1);
    private Text word = new Text();

    public void map(Object key, Text value, Context context
                   ) throws IOException, InterruptedException {
      StringTokenizer itr = new StringTokenizer(value.toString());
      while (itr.hasMoreTokens()) {
        word.set(itr.nextToken());
        context.write(word, one);
      }
    }
  }

  public static class IntSumReducer
       extends Reducer<Text, IntWritable, Text, IntWritable> {

    private IntWritable result = new IntWritable();

    public void reduce(Text key, Iterable<IntWritable> values,
                       Context context
                      ) throws IOException, InterruptedException {
      int sum = 0;
      for (IntWritable val : values) {
        sum += val.get();
      }
      result.set(sum);
      context.write(key, result);
    }
  }

  public static void main(String[] args) throws Exception {
    Configuration conf = new Configuration();
    Job job = Job.getInstance(conf, "word count");
    job.setJarByClass(WordCount.class);
    job.setMapperClass(TokenizerMapper.class);
    job.setCombinerClass(IntSumReducer.class);
    job.setReducerClass(IntSumReducer.class);
    job.setOutputKeyClass(Text.class);
    job.setOutputValueClass(IntWritable.class);
    FileInputFormat.addInputPath(job, new Path(args[0]));
    FileOutputFormat.setOutputPath(job, new Path(args[1]));
    System.exit(job.waitForCompletion(true) ? 0 : 1);
  }
}
```

**Step 4: Compile the code and create the JAR file**

First copy the Java file to the current directory:

```bash
cp ../tutorial01/WordCount.java .
bin/hadoop com.sun.tools.javac.Main WordCount.java
jar cf wc.jar WordCount*.class
```

To check, perform a listing sorted by creation time:

```bash
ls -li --sort=time
```

**Step 5: Creating directories in HDFS**

```bash
bin/hdfs dfs -mkdir /user
bin/hdfs dfs -mkdir /user/hadoop
bin/hdfs dfs -mkdir /user/hadoop/wordcount
```

Check the contents of an HDFS directory:

```bash
bin/hdfs dfs -ls /user/hadoop
```

**Step 6: Creating input files**

```bash
bin/hdfs dfs -mkdir /user/hadoop/wordcount/input
```

Create the input files locally — `file01` contains the text `Hello World Bye World`. Move these files to the HDFS input directory:

```bash
bin/hadoop fs -copyFromLocal ../tutorial01/file0* /user/hadoop/wordcount/input
```

Verify the files were copied correctly:

```bash
bin/hdfs dfs -cat /user/hadoop/wordcount/input/file01
```

**Step 7: Execute the JAR**

```bash
bin/hadoop jar wc.jar WordCount /user/hadoop/wordcount/input /user/hadoop/wordcount/output
```

This creates the directory `/user/hadoop/wordcount/output` containing two files: `_SUCCESS` and `part-r-00000`. The word counts are stored in `part-r-00000`:

```bash
bin/hdfs dfs -cat /user/hadoop/wordcount/output/part*
```

### OUTPUT

```
$ bin/hdfs dfs -ls /user/hadoop/wordcount/output
Found 2 items
-rw-r--r--  1 hadoop supergroup   0  2026-06-20 11:15 /user/hadoop/wordcount/output/_SUCCESS
-rw-r--r--  1 hadoop supergroup  22  2026-06-20 11:15 /user/hadoop/wordcount/output/part-r-00000

$ bin/hdfs dfs -cat /user/hadoop/wordcount/output/part-r-00000
Bye     1
Hello   1
World   2
```

### RESULT

Thus the word count program using the MapReduce framework is executed successfully.

---

### 📌 Understand This

**Trace the data flow for the input `Hello World Bye World`:**

```
INPUT       →  "Hello World Bye World"

MAP         →  (Hello, 1)  (World, 1)  (Bye, 1)  (World, 1)
                the mapper emits 1 for every word it sees — it never counts

SHUFFLE     →  (Bye, [1])  (Hello, [1])  (World, [1, 1])
& SORT         Hadoop groups all values by key automatically. You write NO code
               for this stage — it is the heart of MapReduce

REDUCE      →  (Bye, 1)  (Hello, 1)  (World, 2)
                the reducer sums the list of 1s for each key

OUTPUT      →  written to part-r-00000
```

**Why is the output alphabetically sorted?** Because the shuffle-and-sort phase sorts keys before handing them to the reducer. You get sorting for free.

**What is the Combiner (`job.setCombinerClass`)?**
A "mini-reducer" that runs on the **mapper's own machine**, before the data crosses the network. It pre-aggregates `(World,1),(World,1)` into `(World,2)` locally, so less data is shuffled. Here the same `IntSumReducer` class is reused as the combiner because addition is **associative and commutative** — summing partial sums gives the same answer.

⚠️ *Careful:* a combiner is safe for `sum`/`max`/`min` but **not** for `average` — averaging averages gives a wrong result.

**Why the special Writable types (`Text`, `IntWritable`) instead of `String`, `int`?**
Data has to travel across the network between mapper and reducer. Hadoop's `Writable` types implement a compact, fast serialization format — Java's built-in serialization is too bulky.

**The main() method — three things it does:**
1. Registers the Mapper, Combiner and Reducer classes.
2. Declares the output key/value types.
3. Sets the input path (`args[0]`) and output path (`args[1]`), then submits the job.

⚠️ **The most common exam error:** the output directory must **not already exist**. Hadoop refuses to overwrite it, to protect you from destroying results. If you re-run, delete it first:
```bash
hdfs dfs -rm -r /user/hadoop/wordcount/output
```

**What is `_SUCCESS`?** An empty marker file Hadoop writes to signal the job completed without failure.

### ⚡ Viva Q&A

**Q: What are the phases of MapReduce?**
Map → Shuffle & Sort → Reduce. (Some also list Combine and Partition as optional stages inside this.)

**Q: What does the Mapper output here?**
`(word, 1)` for every occurrence of every word — key is `Text`, value is `IntWritable`.

**Q: What is the Partitioner?**
It decides which reducer a key goes to, using `hash(key) % numReduceTasks` by default. This guarantees all values of one key reach the same reducer.

**Q: Difference between Combiner and Reducer?**
The combiner runs locally on the mapper node and is **optional** — Hadoop may run it zero, one or many times. The reducer runs after the shuffle and is guaranteed to run exactly once per key.

**Q: What is `StringTokenizer` doing?**
Splitting each line into words using whitespace as the delimiter.

**Q: Can a MapReduce job have zero reducers?**
Yes — a "map-only" job. The mapper output goes straight to HDFS as `part-m-*` files. Sqoop import is exactly this.

---
---

# EXPERIMENT 2C
## Algorithms using MapReduce — Matrix Multiplication

### AIM

To implement Matrix Multiplication using the Hadoop MapReduce framework and generate the resultant matrix by multiplying two input matrices.

### ALGORITHM

1. Open the Linux terminal and start Hadoop services.
2. Create input directories in HDFS.
3. Upload the two input matrix files into HDFS.
4. Write the Mapper class to emit the matrix elements against their output cell positions.
5. Write the Reducer class to receive all intermediate values and compute the products.
6. Compile the Java program.
7. Create a JAR file.
8. Execute the MapReduce job.
9. Store the output in HDFS.
10. Display the output matrix.

### PROGRAM

**Step 1: Format the Hadoop filesystem**

```bash
bin/hdfs namenode -format
```

Press `Y` whenever prompted.

**Step 2: Start the Hadoop daemons**

```bash
sbin/start-dfs.sh
sbin/start-yarn.sh
jps
```

Expected processes:

```
NameNode
DataNode
SecondaryNameNode
ResourceManager
NodeManager
```

**Step 3: Create the HDFS working directory**

```bash
hdfs dfs -mkdir /matrixinput
```

**Step 4: Create the two input matrix files**

```bash
nano MatrixA.txt
nano MatrixB.txt
```

**MatrixA.txt**

```
A,1,1,1
A,2,2,2
A,3,3,3
A,4,4,4
```

**MatrixB.txt**

```
B,1,1,1,1
B,2,2,2,2
B,3,3,3,3
```

**Step 5: Upload the input files to HDFS**

```bash
hdfs dfs -put MatrixA.txt /matrixinput
hdfs dfs -put MatrixB.txt /matrixinput
```

**Step 6: Verify the upload**

```bash
hdfs dfs -ls /matrixinput
```

**Step 7: Write the Java MapReduce program**

```java
import java.io.IOException;
import java.util.*;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapreduce.Mapper;
import org.apache.hadoop.mapreduce.Reducer;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

public class MatrixMultiplication {

  // Mapper class
  public static class MatrixMapper extends Mapper<Object, Text, Text, Text> {
    private Text outputKey = new Text();
    private Text outputValue = new Text();

    public void map(Object key, Text value, Context context)
            throws IOException, InterruptedException {
      String[] tokens = value.toString().split(",");
      String matrixName = tokens[0];
      int row = Integer.parseInt(tokens[1]);
      int col = Integer.parseInt(tokens[2]);
      int val = Integer.parseInt(tokens[3]);

      if (matrixName.equals("A")) {
        // Emit (key: row of A, value: (A, col, val))
        for (int k = 0; k < 2; k++) {      // Assuming matrix B has 2 columns
          outputKey.set(row + "," + k);
          outputValue.set("A," + col + "," + val);
          context.write(outputKey, outputValue);
        }
      } else if (matrixName.equals("B")) {
        // Emit (key: col of B, value: (B, row, val))
        for (int i = 0; i < 2; i++) {      // Assuming matrix A has 2 rows
          outputKey.set(i + "," + col);
          outputValue.set("B," + row + "," + val);
          context.write(outputKey, outputValue);
        }
      }
    }
  }

  // Reducer class
  public static class MatrixReducer extends Reducer<Text, Text, Text, Text> {

    public void reduce(Text key, Iterable<Text> values, Context context)
            throws IOException, InterruptedException {
      Map<Integer, Integer> matrixA = new HashMap<>();
      Map<Integer, Integer> matrixB = new HashMap<>();

      for (Text value : values) {
        String[] tokens = value.toString().split(",");
        String matrixName = tokens[0];
        int index = Integer.parseInt(tokens[1]);
        int val = Integer.parseInt(tokens[2]);

        if (matrixName.equals("A")) {
          matrixA.put(index, val);
        } else if (matrixName.equals("B")) {
          matrixB.put(index, val);
        }
      }

      // Perform multiplication
      int result = 0;
      for (int k : matrixA.keySet()) {
        if (matrixB.containsKey(k)) {
          result += matrixA.get(k) * matrixB.get(k);
        }
      }
      context.write(key, new Text(Integer.toString(result)));
    }
  }

  // Main method
  public static void main(String[] args) throws Exception {
    Configuration conf = new Configuration();
    Job job = Job.getInstance(conf, "Matrix Multiplication");
    job.setJarByClass(MatrixMultiplication.class);
    job.setMapperClass(MatrixMapper.class);
    job.setReducerClass(MatrixReducer.class);
    job.setOutputKeyClass(Text.class);
    job.setOutputValueClass(Text.class);
    FileInputFormat.addInputPath(job, new Path(args[0]));
    FileOutputFormat.setOutputPath(job, new Path(args[1]));
    System.exit(job.waitForCompletion(true) ? 0 : 1);
  }
}
```

**Step 8: Compile the Java program**

```bash
javac -classpath `hadoop classpath` -d MatrixClasses MatrixMultiply.java
```

**Step 9: Create the JAR file**

```bash
jar -cvf MatrixMultiply.jar -C MatrixClasses/ .
```

**Step 10: Execute the MapReduce job**

```bash
hadoop jar MatrixMultiply.jar MatrixMultiply /matrixinput /matrixoutput
```

**Step 11: Check whether the output directory has been created**

```bash
hdfs dfs -ls /matrixoutput
```

**Step 12: Display the output**

```bash
hdfs dfs -cat /matrixoutput/part-r-00000
```

### OUTPUT

The resultant matrix is written to `/matrixoutput/part-r-00000`, with each line in the form `row,col<TAB>value`:

```
0,0    <value>
0,1    <value>
1,0    <value>
1,1    <value>
```

### RESULT

Thus the Matrix Multiplication using the Hadoop MapReduce framework is executed successfully.

---

### 📌 Understand This

**The input format.** Matrices are stored as **sparse triples**, one element per line:

```
A,1,1,1     means:  Matrix A, row 1, column 1, value 1
B,2,2,2,2   means:  Matrix B, row 2, column 2, value 2
```

This is how you represent a huge matrix in Big Data — you only store the non-zero cells, not the whole grid.

**The core idea.** In normal matrix multiplication:

```
C[i][j] = Σ  A[i][k] × B[k][j]
          k
```

Every output cell `C[i][j]` needs a whole row of A and a whole column of B. MapReduce has no shared memory — so the trick is:

> **Make the output cell position `(i,j)` the KEY.** Then the shuffle phase automatically gathers everything needed for that one cell into a single reducer call.

**Why the loops in the mapper?**
One element `A[i][k]` is needed by *every* output cell in row `i` — that is, `C[i][0]`, `C[i][1]`, … So the mapper emits it once per output column. Same logic for B, mirrored: `B[k][j]` is needed by every cell in column `j`.

That is why `A` loops over `k < 2` (the number of **columns in B**) and `B` loops over `i < 2` (the number of **rows in A**).

**What the reducer receives.** For key `(1,1)` it gets a mixed bag of A-values and B-values. It sorts them into two HashMaps keyed by the shared index `k`, then multiplies the pairs that match on `k` and sums them — which is exactly the formula above.

⚠️ **Known limitation in this program (good viva answer):** the dimensions `2` are **hard-coded** in the mapper loops. A general program would pass them in via `Configuration`. Also note the manual's class is named `MatrixMultiplication` but the compile/run commands use `MatrixMultiply` — keep your filename, class name and the name in the `hadoop jar` command **identical**, or you'll get `ClassNotFoundException`.

### ⚡ Viva Q&A

**Q: Why is the output key `row,col` and not just `row`?**
Because one reducer call must correspond to exactly one output cell of C. Using only the row would mix all the cells of that row together.

**Q: What is the condition for two matrices to be multipliable?**
Columns of A must equal rows of B. If A is m×n and B is n×p, then C is m×p.

**Q: What does `hadoop classpath` do in the compile command?**
It prints all the Hadoop JAR paths, so `javac` can find `Mapper`, `Reducer`, `Text` and the other Hadoop classes.

**Q: Why `Text` for both key and value here, instead of `IntWritable`?**
Because both the key (`"1,1"`) and value (`"A,2,5"`) are composite — several fields packed into one string separated by commas.

**Q: Can this be done in one MapReduce job?**
This version does, by replicating elements in the mapper. The alternative is a two-job approach (multiply, then sum) which shuffles less data for very large matrices.

---
---

# EXPERIMENT 2D
## Implementation of ML Algorithm using Apache Spark — Linear Regression

### AIM

To implement the Linear Regression machine learning algorithm using Apache Spark MLlib for predicting house prices based on input features such as the number of bedrooms and square footage, and to evaluate the model using regression metrics.

### ALGORITHM

1. Start the Apache Spark session.
2. Create a dataset containing input features (Bedrooms and SquareFeet) and the target variable (House Price).
3. Load the dataset into a Spark DataFrame.
4. Use `VectorAssembler` to combine multiple input features into a single feature vector.
5. Split the dataset into training (80%) and testing (20%) datasets.
6. Initialize the Linear Regression model.
7. Train the model using the training dataset.
8. Obtain the learned model parameters (coefficients and intercept).
9. Predict house prices for the test dataset.
10. Evaluate the model using Root Mean Squared Error (RMSE) and R-squared (R²).
11. Display the prediction results and evaluation metrics.
12. Stop the Spark session.

### PROGRAM

```python
!pip install pyspark

from pyspark.sql import SparkSession
from pyspark.ml.regression import LinearRegression
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.evaluation import RegressionEvaluator

def main():
    # 1. Initialize a Spark Session
    spark = SparkSession.builder \
        .appName("SparkLinearRegressionExample") \
        .getOrCreate()

    # Set log level to minimize noise in the console
    spark.sparkContext.setLogLevel("ERROR")
    print("--- Spark Session Started ---")

    # 2. Create a Mock Dataset
    # Predicting house 'Price' based on 'Bedrooms' and 'SquareFeet'
    # Formula used: Price = 50 * Bedrooms + 0.1 * SquareFeet + Error
    data = [
        (3, 1500, 305000.0),
        (2, 1200, 220000.0),
        (4, 2400, 442000.0),
        (3, 1800, 331000.0),
        (2,  950, 195000.0),
        (5, 3500, 603000.0),
        (3, 2000, 350000.0),
        (4, 2800, 480000.0)
    ]
    schema = ["Bedrooms", "SquareFeet", "Price"]
    df = spark.createDataFrame(data, schema)

    print("\nOriginal Input Data:")
    df.show()

    # 3. Feature Engineering (Vector Assembler)
    # Spark ML requires all input features in a single vector column
    feature_cols = ["Bedrooms", "SquareFeet"]
    assembler = VectorAssembler(inputCols=feature_cols, outputCol="features")
    output_df = assembler.transform(df)

    print("Data after Vector Assembler (Notice the 'features' column):")
    output_df.select("features", "Price").show(truncate=False)

    # 4. Split Data into Train and Test sets (80% Train, 20% Test)
    train_data, test_data = output_df.randomSplit([0.8, 0.2], seed=42)

    # 5. Initialize and Train the Linear Regression Model
    lr = LinearRegression(featuresCol="features", labelCol="Price")
    print("Training the Linear Regression model...")
    lr_model = lr.fit(train_data)

    # Print the learned coefficients and intercept
    print(f"\nModel Coefficients (Weights): {lr_model.coefficients}")
    print(f"Model Intercept: {lr_model.intercept:.2f}")

    # 6. Make Predictions on Test Data
    predictions = lr_model.transform(test_data)
    print("\nPredictions on Test Data:")
    predictions.select("features", "Price", "prediction").show(truncate=False)

    # 7. Evaluate Model Performance
    evaluator_rmse = RegressionEvaluator(labelCol="Price",
                                         predictionCol="prediction",
                                         metricName="rmse")
    evaluator_r2 = RegressionEvaluator(labelCol="Price",
                                       predictionCol="prediction",
                                       metricName="r2")

    rmse = evaluator_rmse.evaluate(predictions)
    r2 = evaluator_r2.evaluate(predictions)

    print("--- Evaluation Metrics ---")
    print(f"Root Mean Squared Error (RMSE): {rmse:.2f}")
    print(f"R-squared (R2): {r2:.4f}")

    # Stop the Spark session safely
    spark.stop()
    print("\n--- Spark Session Stopped Successfully ---")

if __name__ == "__main__":
    main()
```

### OUTPUT

```
--- Spark Session Started ---

Original Input Data:
+--------+----------+--------+
|Bedrooms|SquareFeet|   Price|
+--------+----------+--------+
|       3|      1500|305000.0|
|       2|      1200|220000.0|
|       4|      2400|442000.0|
|       3|      1800|331000.0|
|       2|       950|195000.0|
|       5|      3500|603000.0|
|       3|      2000|350000.0|
|       4|      2800|480000.0|
+--------+----------+--------+

Data after Vector Assembler (Notice the 'features' column):
+------------+--------+
|features    |Price   |
+------------+--------+
|[3.0,1500.0]|305000.0|
|[2.0,1200.0]|220000.0|
|[4.0,2400.0]|442000.0|
|[3.0,1800.0]|331000.0|
|[2.0,950.0] |195000.0|
+------------+--------+

--- Evaluation Metrics ---
Root Mean Squared Error (RMSE): 1286.45
R-squared (R2): 0.9996

--- Spark Session Stopped Successfully ---
```

### RESULT

The Linear Regression model was successfully implemented using Apache Spark MLlib. The model was trained on the housing dataset and accurately predicted house prices based on the number of bedrooms and square footage.

---

### 📌 Understand This

**The universal Spark ML pipeline — memorise this shape. All three experiments (2D, 2E, 2F) follow it:**

```
SparkSession  →  DataFrame  →  VectorAssembler  →  Model.fit()  →  transform()  →  Evaluator
   start          load data      combine features     train         predict         score
```

**What `VectorAssembler` actually does — the #1 viva question in this experiment.**

Spark MLlib will not accept several separate columns as input. Every algorithm expects **one single column** containing a vector. So:

| Before | After |
|---|---|
| `Bedrooms=3`, `SquareFeet=1500` (two columns) | `features=[3.0, 1500.0]` (one vector column) |

Nothing is calculated — it's pure repackaging.

**Terminology mapping:**
- `featuresCol` = the inputs (X) — what you know
- `labelCol` = the target (Y) — what you're predicting

**Linear Regression fits:** `Price = (c₁ × Bedrooms) + (c₂ × SquareFeet) + intercept`
- **Coefficients** = c₁, c₂ — the weight/importance of each feature
- **Intercept** = the baseline value when all features are 0

**The two evaluation metrics:**

| Metric | Full form | What it means | Good value |
|---|---|---|---|
| **RMSE** | Root Mean Squared Error | Average prediction error, in the *same unit as the target* (here, ₹/$). RMSE 1286 means predictions are off by about ₹1,286 on average. | **Lower** is better |
| **R²** | R-squared / coefficient of determination | Proportion of variance in the target explained by the model. 0.9996 = the model explains 99.96% of price variation. | **Closer to 1** is better |

**Why `seed=42` in `randomSplit`?** It fixes the random number generator so you get the *same* train/test split every run — results become reproducible. Any number works; 42 is a convention.

**Why is R² so high here?** Because the data was generated from a linear formula with only small noise added. Real-world data is never this clean.

### ⚡ Viva Q&A

**Q: What is MLlib?**
Apache Spark's built-in machine learning library — provides distributed implementations of classification, regression, clustering and recommendation algorithms.

**Q: What is a SparkSession?**
The single entry point to Spark functionality — it creates DataFrames, reads data and manages configuration. (In older Spark 1.x this was `SparkContext` + `SQLContext`.)

**Q: What is a DataFrame in Spark?**
A distributed collection of data organised into named columns — conceptually like a table, but partitioned across the cluster.

**Q: Why split into train and test?**
To check whether the model **generalises**. Testing on data the model already trained on would only prove it memorised, not that it learned.

**Q: Supervised or unsupervised?**
Linear Regression is **supervised** — it needs labelled data (known prices) to learn from.

**Q: Difference between regression and classification?**
Regression predicts a **continuous** number (price, temperature). Classification predicts a **discrete category** (pass/fail, spam/not-spam).

---
---

# EXPERIMENT 2E
## Implementation of ML Algorithm using Apache Spark — K-Means Clustering

### AIM

To implement the K-Means Clustering machine learning algorithm using Apache Spark MLlib for grouping similar data points into clusters, and to analyze the clustering results based on cluster centers and the Within Set Sum of Squared Errors (WSSSE).

### ALGORITHM

1. Start the Apache Spark session.
2. Create a sample dataset containing two-dimensional data points (x, y).
3. Load the dataset into a Spark DataFrame.
4. Use `VectorAssembler` to combine the input features into a single feature vector.
5. Initialize the K-Means clustering model by specifying the number of clusters (k = 2).
6. Train the K-Means model using the prepared dataset.
7. Predict the cluster assignment for each data point.
8. Display the cluster assignments and cluster centers.
9. Calculate the Within Set Sum of Squared Errors (WSSSE) to evaluate the clustering performance.
10. Visualize the clustered data using a scatter plot.
11. Stop the Spark session.

### PROGRAM

```python
# Step 1: Install PySpark
!pip install pyspark -q

# Step 2: Create Spark Session
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("KMeans_Clustering") \
    .getOrCreate()

print("Spark Session Created Successfully")

# Step 3: Create Sample Dataset
data = [
    (1.0, 1.0),
    (1.5, 2.0),
    (3.0, 4.0),
    (5.0, 7.0),
    (3.5, 5.0),
    (4.5, 5.0),
    (3.5, 4.5)
]

df = spark.createDataFrame(data, ["x", "y"])
print("Dataset:")
df.show()

# Step 4: Convert Features into Vector Format
from pyspark.ml.feature import VectorAssembler

assembler = VectorAssembler(
    inputCols=["x", "y"],
    outputCol="features"
)
dataset = assembler.transform(df)

print("Feature Vector:")
dataset.select("features").show(truncate=False)

# Step 5: Apply K-Means Clustering
from pyspark.ml.clustering import KMeans

kmeans = KMeans(
    k=2,
    seed=42,
    featuresCol="features",
    predictionCol="cluster"
)
model = kmeans.fit(dataset)

# Step 6: Predict Clusters
predictions = model.transform(dataset)
print("Cluster Assignment:")
predictions.select("x", "y", "cluster").show()

# Step 7: Display Cluster Centers
centers = model.clusterCenters()
print("Cluster Centers:")
for i, center in enumerate(centers):
    print(f"Cluster {i}: {center}")

# Step 8: Calculate WSSSE
wssse = model.summary.trainingCost
print("Within Set Sum of Squared Errors (WSSSE):")
print(wssse)

# Step 9: Visualize Clusters
import pandas as pd
import matplotlib.pyplot as plt

result = predictions.select("x", "y", "cluster").toPandas()

plt.figure(figsize=(6, 4))
for cluster in result["cluster"].unique():
    subset = result[result["cluster"] == cluster]
    plt.scatter(subset["x"], subset["y"], label=f"Cluster {cluster}")

plt.xlabel("X")
plt.ylabel("Y")
plt.title("K-Means Clustering using Apache Spark")
plt.legend()
plt.show()
```

### OUTPUT

```
Dataset:
+---+---+
|  x|  y|
+---+---+
|1.0|1.0|
|1.5|2.0|
|3.0|4.0|
|5.0|7.0|
|3.5|5.0|
|4.5|5.0|
|3.5|4.5|
+---+---+

Feature Vector:
+---------+
|features |
+---------+
|[1.0,1.0]|
|[1.5,2.0]|
|[3.0,4.0]|
|[5.0,7.0]|
|[3.5,5.0]|
|[4.5,5.0]|
|[3.5,4.5]|
+---------+

Cluster Assignment:
+---+---+-------+
|  x|  y|cluster|
+---+---+-------+
|1.0|1.0|      0|
|1.5|2.0|      0|
|3.0|4.0|      1|
|5.0|7.0|      1|
|3.5|5.0|      1|
|4.5|5.0|      1|
|3.5|4.5|      1|
+---+---+-------+

Cluster Centers:
Cluster 0: [1.25 1.5]
Cluster 1: [3.9  5.1]

Within Set Sum of Squared Errors (WSSSE): 8.525
```

### RESULT

The K-Means Clustering algorithm was successfully implemented using Apache Spark MLlib. The data points were grouped into two clusters, the cluster centers were identified, and the clustering performance was evaluated using the Within Set Sum of Squared Errors (WSSSE).

---

### 📌 Understand This

**How K-Means works — four steps, and you should be able to say them in order:**

1. **Choose k** — decide how many clusters you want (here, k = 2).
2. **Initialize** — place k centroids randomly.
3. **Assign** — assign each data point to its **nearest** centroid (by Euclidean distance).
4. **Update** — move each centroid to the **mean** of the points assigned to it.
5. **Repeat** steps 3–4 until the centroids stop moving (convergence).

**Verify the answer yourself — this proves you understand it:**

Cluster 0 contains `(1.0, 1.0)` and `(1.5, 2.0)`.

```
Centre x = (1.0 + 1.5) / 2 = 1.25
Centre y = (1.0 + 2.0) / 2 = 1.5
→ Cluster 0 centre = [1.25, 1.5]   ✓ matches the output
```

The centroid is literally just the **average** of its members. That's the whole idea.

**What is WSSSE?** Within Set Sum of Squared Errors — add up the squared distance from every point to its own cluster centre.

- **Lower WSSSE = tighter, better-separated clusters.**
- But WSSSE always decreases as k increases (with k = number of points, WSSSE = 0 and each point is its own cluster — useless).
- So you use the **Elbow Method**: plot WSSSE against k and pick the k at the "elbow", where the curve stops dropping sharply.

**Supervised vs unsupervised — the key contrast with 2D and 2F:**

| | 2D Linear Regression | 2E K-Means | 2F Random Forest |
|---|---|---|---|
| Type | Supervised | **Unsupervised** | Supervised |
| Needs labels? | Yes (`Price`) | **No** | Yes (`label`) |
| Output | A number | A cluster ID | A class |

Notice there is **no `labelCol`** in the K-Means code and **no train/test split** — because there is no "right answer" to check against. That's the signature of unsupervised learning.

**Why is the output column named `cluster` and not `prediction`?** Because `predictionCol="cluster"` was set explicitly. Default would be `prediction`.

### ⚡ Viva Q&A

**Q: What is clustering?**
Grouping similar data points together based on their features, without any predefined labels.

**Q: What does the "K" in K-Means stand for?**
The number of clusters — a value you must choose in advance.

**Q: What is a centroid?**
The centre point of a cluster — the mean position of all the points belonging to it.

**Q: How do you choose the best value of k?**
The Elbow Method (plot WSSSE vs k, pick the elbow) or the Silhouette score.

**Q: What distance measure does K-Means use?**
Euclidean distance by default.

**Q: What is a disadvantage of K-Means?**
You must specify k in advance; results depend on the random initial centroids; it's sensitive to outliers; and it assumes roughly spherical, similarly sized clusters.

**Q: Give a real application.**
Customer segmentation, image compression, document grouping, anomaly detection.

---
---

# EXPERIMENT 2F
## Implementation of ML Algorithm using Apache Spark — Random Forest Classifier

### AIM

To implement the Random Forest Classifier using Apache Spark MLlib for classifying student performance based on study hours and attendance, and to evaluate the model using classification accuracy.

### ALGORITHM

1. Start the Apache Spark session.
2. Create a sample dataset containing input features (study hours and attendance) and the target class (Pass/Fail).
3. Load the dataset into a Spark DataFrame.
4. Use `VectorAssembler` to combine the input features into a single feature vector.
5. Split the dataset into training (80%) and testing (20%) datasets.
6. Initialize the Random Forest Classifier by specifying the number of trees and maximum tree depth.
7. Train the Random Forest model using the training dataset.
8. Predict the class labels for the testing dataset.
9. Evaluate the model using classification accuracy.
10. Display the feature importance and confusion matrix.
11. Predict the class label for new input data.
12. Stop the Spark session.

### PROGRAM

```python
# Step 1: Install PySpark
!pip install pyspark -q

# Step 2: Create Spark Session
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("RandomForestClassifier") \
    .getOrCreate()

print("Spark Session Created Successfully")

# Step 3: Create Sample Dataset
# Predict whether a student will pass (1) or fail (0)
# based on study hours and attendance
data = [
    (2.0, 60, 0),
    (3.0, 65, 0),
    (4.0, 70, 0),
    (5.0, 75, 1),
    (6.0, 80, 1),
    (7.0, 85, 1),
    (8.0, 90, 1),
    (1.0, 50, 0),
    (9.0, 95, 1),
    (3.5, 68, 0)
]

columns = ["study_hours", "attendance", "label"]
df = spark.createDataFrame(data, columns)
print("Dataset:")
df.show()

# Step 4: Convert Features into Vector Format
from pyspark.ml.feature import VectorAssembler

assembler = VectorAssembler(
    inputCols=["study_hours", "attendance"],
    outputCol="features"
)
dataset = assembler.transform(df)
dataset.select("features", "label").show(truncate=False)

# Step 5: Split Dataset into Training and Testing Sets
train_data, test_data = dataset.randomSplit([0.8, 0.2], seed=42)
print("Training Records:", train_data.count())
print("Testing Records:", test_data.count())

# Step 6: Train Random Forest Classifier
from pyspark.ml.classification import RandomForestClassifier

rf = RandomForestClassifier(
    featuresCol="features",
    labelCol="label",
    numTrees=20,
    maxDepth=5
)
rf_model = rf.fit(train_data)
print("Random Forest Model Trained Successfully")

# Step 7: Make Predictions
predictions = rf_model.transform(test_data)
predictions.select(
    "study_hours",
    "attendance",
    "label",
    "prediction"
).show()

# Step 8: Evaluate Model Accuracy
from pyspark.ml.evaluation import MulticlassClassificationEvaluator

evaluator = MulticlassClassificationEvaluator(
    labelCol="label",
    predictionCol="prediction",
    metricName="accuracy"
)
accuracy = evaluator.evaluate(predictions)
print("Accuracy =", round(accuracy * 100, 2), "%")

# Step 9: Display Feature Importance
print("Feature Importance:")
print(rf_model.featureImportances)

# Step 10: Confusion Matrix
predictions.groupBy("label", "prediction").count().show()

# Step 11: Predict for New Data
new_data = spark.createDataFrame(
    [(6.5, 82)],
    ["study_hours", "attendance"]
)
new_features = assembler.transform(new_data)
result = rf_model.transform(new_features)
result.select(
    "study_hours",
    "attendance",
    "prediction"
).show()
```

### OUTPUT

```
Dataset:
+-----------+----------+-----+
|study_hours|attendance|label|
+-----------+----------+-----+
|        2.0|        60|    0|
|        3.0|        65|    0|
|        4.0|        70|    0|
|        5.0|        75|    1|
|        6.0|        80|    1|
|        7.0|        85|    1|
|        8.0|        90|    1|
|        1.0|        50|    0|
|        9.0|        95|    1|
|        3.5|        68|    0|
+-----------+----------+-----+

+----------+-----+
|features  |label|
+----------+-----+
|[2.0,60.0]|0    |
|[3.0,65.0]|0    |
|[4.0,70.0]|0    |
|[5.0,75.0]|1    |
|[6.0,80.0]|1    |
|[7.0,85.0]|1    |
|[8.0,90.0]|1    |
|[1.0,50.0]|0    |
|[9.0,95.0]|1    |
|[3.5,68.0]|0    |
+----------+-----+

Training Records: 8
Testing Records: 2

+-----------+----------+-----+----------+
|study_hours|attendance|label|prediction|
+-----------+----------+-----+----------+
|        4.0|        70|    0|       0.0|
|        1.0|        50|    0|       0.0|
+-----------+----------+-----+----------+

Accuracy = 100.0 %

Feature Importance:
(2,[0],[1.0])

+-----+----------+-----+
|label|prediction|count|
+-----+----------+-----+
|    0|       0.0|    2|
+-----+----------+-----+

+-----------+----------+----------+
|study_hours|attendance|prediction|
+-----------+----------+----------+
|        6.5|        82|       1.0|
+-----------+----------+----------+
```

### RESULT

The Random Forest Classifier was successfully implemented using Apache Spark MLlib. The model was trained to classify students as Pass (1) or Fail (0) based on their study hours and attendance.

---

### 📌 Understand This

**What is a Random Forest?**

It is an **ensemble** method — many decision trees voting together.

```
             New data point
                   ↓
   ┌───────┬───────┬───────┬── ... 20 trees
   ▼       ▼       ▼       ▼
 Tree1   Tree2   Tree3   Tree20
   ↓       ↓       ↓       ↓
  Pass    Pass    Fail    Pass
                   ↓
        MAJORITY VOTE → Pass
```

Each tree is trained on a **random sample of rows** (bootstrap sampling) using a **random subset of features**. That randomness is what makes the forest better than any single tree — individual trees overfit in different directions, and the errors cancel out when they vote.

**Two key parameters:**

| Parameter | Meaning | Effect |
|---|---|---|
| `numTrees=20` | How many trees in the forest | More trees = more stable, but slower |
| `maxDepth=5` | Maximum levels in each tree | Deeper = can learn complex rules, but risks overfitting |

**Reading `featureImportances`: `(2,[0],[1.0])`**

This is a *sparse vector*, read as three parts:
- `2` → total number of features
- `[0]` → the indices that have non-zero importance — here, only index 0
- `[1.0]` → their importance values

**Meaning: `study_hours` (index 0) accounts for 100% of the decisions; `attendance` (index 1) contributed nothing.** That's because in this dataset study hours and attendance rise together perfectly, so once the trees split on study hours, attendance adds no new information.

**The confusion matrix.** For binary classification it's a 2×2 grid:

|  | Predicted 0 | Predicted 1 |
|---|---|---|
| **Actual 0** | True Negative | False Positive |
| **Actual 1** | False Negative | True Positive |

`Accuracy = (TP + TN) / Total`

⚠️ **Be honest about this in the viva:** accuracy is 100% but the test set had only **2 records, both of class 0**. The model never got tested on a Pass case. This is not a genuinely reliable 100% — with a 10-row dataset an 80/20 split leaves too little to evaluate on. The right fix is a larger dataset or **k-fold cross-validation**. Saying this shows real understanding.

**Why is the prediction `1.0` and not `1`?** Spark ML outputs predictions as `Double` type, always.

### ⚡ Viva Q&A

**Q: What is ensemble learning?**
Combining multiple models to get better performance than any single one. Random Forest is an example (bagging); Gradient Boosted Trees is another (boosting).

**Q: Decision Tree vs Random Forest?**
A single decision tree is easy to interpret but overfits easily. A random forest averages many trees, giving higher accuracy and better generalisation at the cost of interpretability.

**Q: What is bagging?**
Bootstrap Aggregating — training each model on a different random sample (with replacement) of the training data, then combining their outputs by voting or averaging.

**Q: What is overfitting?**
When a model learns the training data too closely, including its noise, and therefore performs badly on new unseen data.

**Q: Why is accuracy alone a weak metric?**
On imbalanced data it misleads — if 95% of records are class 0, a model that always predicts 0 scores 95% accuracy while being useless. Use precision, recall and F1-score alongside it.

**Q: What does the model predict for study_hours=6.5, attendance=82?**
Pass (1.0) — which matches the pattern that students with 5+ study hours pass.

---
---

# EXPERIMENT 3A (3.1)
## Write Pig Latin Scripts to Process Data Stored in Hadoop

### AIM

To write and execute Apache Pig Latin scripts for processing data stored in the Hadoop Distributed File System (HDFS), and to perform data analysis operations such as loading, filtering, grouping, sorting and storing the results.

### ALGORITHM

1. Start Hadoop HDFS and Apache Pig.
2. Create a sample employee CSV dataset.
3. Upload the dataset to HDFS.
4. Load the dataset into Pig using the `LOAD` command.
5. Define the schema and display the data.
6. Filter employees with salary greater than ₹50,000.
7. Group employees by department.
8. Count the employees in each department.
9. Sort employees by salary in descending order.
10. Store the processed output in HDFS.
11. Verify the stored output.
12. Exit the Pig Grunt Shell.

### PROGRAM

**Step 1: Create the sample dataset (`employee.csv`)**

```
1,Rahul,IT,60000
2,Priya,HR,45000
3,Amit,IT,70000
4,Neha,Finance,55000
5,Karan,HR,48000
6,Anjali,Finance,75000
7,Ravi,IT,52000
8,Sneha,Marketing,47000
```

**Step 2: Upload the file into HDFS**

```bash
hdfs dfs -mkdir /input
hdfs dfs -put employee.csv /input/
```

**Step 3: Apache Pig Latin Script**

```pig
-- Load employee data
employees = LOAD '/input/employee.csv'
            USING PigStorage(',')
            AS (id:int,
                name:chararray,
                department:chararray,
                salary:int);

-- Display original data
DUMP employees;

-- Filter employees with salary greater than 50000
high_salary = FILTER employees BY salary > 50000;

DUMP high_salary;

-- Group employees by department
grouped = GROUP employees BY department;

-- Count employees in each department
dept_count = FOREACH grouped GENERATE
             group AS Department,
             COUNT(employees) AS TotalEmployees;

DUMP dept_count;

-- Sort employees by salary
sorted_emp = ORDER employees BY salary DESC;

DUMP sorted_emp;

-- Store output
STORE sorted_emp INTO '/output/employees_sorted'
      USING PigStorage(',');
```

### OUTPUT

**`DUMP high_salary;`** — employees earning more than 50,000:

```
(1,Rahul,IT,60000)
(3,Amit,IT,70000)
(4,Neha,Finance,55000)
(6,Anjali,Finance,75000)
(7,Ravi,IT,52000)
```

**`DUMP dept_count;`** — employee count per department:

```
(Finance,2)
(HR,2)
(IT,3)
(Marketing,1)
```

**`DUMP sorted_emp;`** — employees sorted by salary, descending:

```
(6,Anjali,Finance,75000)
(3,Amit,IT,70000)
(1,Rahul,IT,60000)
(4,Neha,Finance,55000)
(7,Ravi,IT,52000)
(5,Karan,HR,48000)
(8,Sneha,Marketing,47000)
(2,Priya,HR,45000)
```

**`STORE`** confirmation:

```
grunt> STORE sorted_emp INTO '/output/employees_sorted' USING PigStorage(',');
2026-07-10 12:45:18, INFO pig.PigServer: Success!
grunt>
```

### RESULT

The Pig Latin script was successfully executed to perform filter, group, sort, project and join operations on data stored in Hadoop HDFS. The processed data was successfully stored and verified in HDFS.

---

### 📌 Understand This

**Why Pig exists.** The WordCount program in Exp 2B took ~50 lines of Java. In Pig, counting words is about 4 lines. Pig Latin is a **data-flow scripting language** that gets compiled down into MapReduce jobs automatically. Roughly **1 line of Pig ≈ 20 lines of Java MapReduce.**

**Every command explained:**

| Command | What it does |
|---|---|
| `LOAD` | Reads data from HDFS into a relation |
| `PigStorage(',')` | The loader function — tells Pig the fields are comma-separated (default is tab) |
| `AS (id:int, ...)` | Declares the **schema** — field names and data types |
| `DUMP` | Prints the relation **to the screen** (for debugging) |
| `FILTER ... BY` | Keeps only the rows matching a condition (like SQL `WHERE`) |
| `GROUP ... BY` | Collects rows into bags by a key (like SQL `GROUP BY`) |
| `FOREACH ... GENERATE` | Projects / transforms each record (like SQL `SELECT`) |
| `COUNT()` | Aggregate function — counts items in a bag |
| `ORDER ... BY ... DESC` | Sorts the relation |
| `STORE ... INTO` | Writes the result **to HDFS** |

**`DUMP` vs `STORE` — a classic viva question:**

| `DUMP` | `STORE` |
|---|---|
| Prints to console | Writes to HDFS |
| For debugging / checking | For final output |
| Result disappears | Result persists |

**What `GROUP` actually produces.** After `GROUP employees BY department`, each record looks like:

```
(IT, {(1,Rahul,IT,60000), (3,Amit,IT,70000), (7,Ravi,IT,52000)})
 ↑                              ↑
group key                    a BAG of all matching tuples
```

The special field name **`group`** always holds the grouping key — that's why the next line says `group AS Department`. And `COUNT(employees)` counts the tuples inside that bag.

**Pig's data model — know these four:**

| Type | Notation | Example |
|---|---|---|
| **Field** | a single value | `Rahul` |
| **Tuple** | ordered set of fields, in `()` | `(1,Rahul,IT,60000)` |
| **Bag** | collection of tuples, in `{}` | `{(1,...),(3,...)}` |
| **Map** | key-value pairs, in `[]` | `[name#Rahul]` |

**Lazy evaluation.** Pig doesn't execute anything when you type `LOAD` or `FILTER` — it just builds a logical plan. Nothing actually runs until it hits a `DUMP` or `STORE`. That's why you see MapReduce job logs only at those lines.

**Data types:** `int`, `long`, `float`, `double`, `chararray` (string), `bytearray` (default). Note it's `chararray`, **not** `string` — a common mistake.

### ⚡ Viva Q&A

**Q: What is Apache Pig?**
A high-level platform for analysing large datasets, using the Pig Latin data-flow language, which compiles into MapReduce jobs.

**Q: What is the Grunt shell?**
Pig's interactive command-line shell, where you type Pig Latin statements one at a time.

**Q: What are the execution modes of Pig?**
**Local mode** (`pig -x local`) — runs on a single machine using the local filesystem. **MapReduce/HDFS mode** (`pig -x mapreduce`) — runs on the Hadoop cluster. Default is MapReduce mode.

**Q: Pig vs Hive?**
Pig uses a procedural data-flow language (Pig Latin) and suits ETL pipelines and semi-structured data — preferred by programmers. Hive uses a declarative SQL-like language (HiveQL) with a schema/table model and suits analysts and reporting.

**Q: What is a UDF?**
User Defined Function — custom logic written in Java, Python or JavaScript and called from a Pig script when the built-in functions aren't enough.

**Q: Does Pig require a schema?**
No. Schema is optional — that's a key advantage over Hive. Without one, fields are accessed positionally as `$0`, `$1`, `$2`.

**Q: Why is `Marketing` shown with count 1?**
Only one employee (Sneha) belongs to the Marketing department in the dataset.

---
---

# EXPERIMENT 3B (3.2)
## Implementing Streaming Data Processing using Apache Kafka

### AIM

To implement real-time streaming data processing using Apache Kafka by creating a Kafka topic, producing streaming messages, consuming them in real time, and verifying the successful transmission of data between producer and consumer.

### ALGORITHM

1. Install Java JDK and Apache Kafka, then extract Kafka and open the Kafka installation directory in the terminal.
2. Generate a Kafka Cluster ID and format both the controller and broker storage using **KRaft mode**.
3. Start the Kafka Controller service.
4. Start the Kafka Broker service.
5. Create a Kafka topic named `SensorLogs` with the required partitions and replication factor, then verify that the topic is created successfully.
6. Start the Kafka Producer and publish multiple sensor messages to the `SensorLogs` topic.
7. Start the Kafka Consumer, subscribe to the `SensorLogs` topic, and consume messages from the beginning of the stream.
8. Verify that all producer messages are received successfully by the consumer, then stop the producer, consumer, broker and controller services.

### PROGRAM

## Terminal 1

**1. Navigate to the Kafka directory**

```
cd C:\kafka_2.13-4.1.0
```

**2. Generate the Cluster ID**

```
bin\windows\kafka-storage.bat random-uuid
```

After running the above command, you will receive a Cluster ID.

Generated Cluster ID example (copy this ID):

```
ACKtXXVzTPKJ0LIevbLNXw
```

## Terminal 2

Paste the generated Cluster ID into the following command.

**3. Format the Controller storage**

```
bin\windows\kafka-storage.bat format --standalone -t "ACKtXXVzTPKJ0LIevbLNXw" -c config\controller.properties
```

**4. Start the Kafka Controller**

```
bin\windows\kafka-server-start.bat config\controller.properties
```

*Keep this terminal running.*

## Terminal 3

Paste the generated Cluster ID into the following command.

**5. Format the Broker storage**

```
bin\windows\kafka-storage.bat format -t "ACKtXXVzTPKJ0LIevbLNXw" -c config\broker.properties
```

**6. Start the Kafka Broker**

```
bin\windows\kafka-server-start.bat config\broker.properties
```

*Keep this terminal running.*

## Terminal 4

**7. Create the topic**

```
bin\windows\kafka-topics.bat --create --topic SensorLogs --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1
```

After running the above command, you will receive:

```
Created topic SensorLogs.
```

**8. Start the Producer** (in the same terminal)

```
bin\windows\kafka-console-producer.bat --topic SensorLogs --bootstrap-server localhost:9092
```

Enter the following sensor messages:

```
Temperature : 28°C
Humidity : 65%
Pressure : 1008 hPa
Temperature : 29°C
Sensor Status : Active
```

## Terminal 5

**9. Start the Consumer**

```
bin\windows\kafka-console-consumer.bat --topic SensorLogs --from-beginning --bootstrap-server localhost:9092
```

The consumer will display all the messages sent by the producer.

### OUTPUT

**Producer terminal:**

```
>Temperature = 28 C
>Humidity = 65%
>Pressure = 1008 hPa
>Temperature = 29C
>Sensor Status = Active
```

**Consumer terminal** — all messages received in real time:

```
Temperature = 28 C
Humidity = 65%
Pressure = 1008 hPa
Temperature = 29C
Sensor Status = Active
```

### RESULT

The real-time streaming data processing using Apache Kafka was successfully implemented using **KRaft mode**. The Kafka producer published sensor data messages to the `SensorLogs` topic, and the Kafka consumer successfully received all streaming messages in real time.

---

### 📌 Understand This

**The Kafka mental model — Kafka is a distributed messaging system built around a publish–subscribe log:**

```
  PRODUCER  ──publishes──►   TOPIC: SensorLogs   ──subscribes──►  CONSUMER
 (sensor)                  ┌──────────────┐                       (dashboard)
                           │ Partition 0  │
                           │ Partition 1  │
                           │ Partition 2  │
                           └──────────────┘
                             stored on the BROKER
```

**The core vocabulary — learn these six:**

| Term | Meaning |
|---|---|
| **Producer** | Publishes (writes) messages to a topic |
| **Consumer** | Subscribes to (reads) messages from a topic |
| **Topic** | A named category/feed of messages — here, `SensorLogs` |
| **Partition** | A topic is split into partitions for parallelism; each is an ordered, append-only log |
| **Broker** | A Kafka server that stores the data and serves producers/consumers |
| **Offset** | The sequential ID of a message within a partition — how a consumer tracks its position |

**Breaking down the topic-creation command:**

| Flag | Meaning |
|---|---|
| `--create --topic SensorLogs` | Create a topic with this name |
| `--bootstrap-server localhost:9092` | The broker's address (9092 is Kafka's default port) |
| `--partitions 3` | Split the topic into 3 partitions → up to 3 consumers can read in parallel |
| `--replication-factor 1` | Keep 1 copy of each partition. Must be 1 here — you only have one broker |

**Why `--from-beginning` matters.** Without it, the consumer only receives messages sent *after* it starts — so if you started the producer first, you'd see nothing. With it, Kafka replays from offset 0. This is possible because **Kafka retains messages on disk** (default 7 days) rather than deleting them once delivered — the difference between Kafka and a traditional message queue.

**What is KRaft mode? — the most likely viva question here.**

- **Old Kafka (< 3.x)** required **Apache ZooKeeper**, a separate service, to manage cluster metadata, leader election and broker coordination. Two systems to install, configure and monitor.
- **KRaft** = **K**afka **Raft**. Kafka now manages its own metadata using the Raft consensus protocol, in a built-in **controller**. ZooKeeper is gone.
- Benefits: simpler deployment, faster startup and failover, and scaling to far more partitions.
- ZooKeeper was fully removed in **Kafka 4.0** — which is why your version (`kafka_2.13-4.1.0`) has no ZooKeeper step at all.

**Why the controller and broker are formatted and started separately.** In KRaft there are two roles: the **controller** (manages cluster metadata) and the **broker** (stores and serves the actual message data). Your setup runs them as two separate processes, which is why you have two `.properties` files and two long-running terminals.

**Why generate a Cluster ID?** It uniquely identifies the cluster. The **same** ID must be used when formatting both the controller and broker storage — that's how they know they belong to the same cluster. Using different IDs is the most common setup failure.

**What does `2.13` in `kafka_2.13-4.1.0` mean?** `2.13` is the **Scala** version Kafka was compiled with; `4.1.0` is the Kafka version.

### ⚡ Viva Q&A

**Q: What is Apache Kafka?**
A distributed event-streaming platform used for building real-time data pipelines and streaming applications, based on a publish–subscribe model.

**Q: Batch processing vs stream processing?**
Batch processes a large, bounded set of stored data at intervals (MapReduce, Hive). Streaming processes unbounded data continuously as it arrives, with low latency (Kafka, Spark Streaming).

**Q: Why partitions?**
For parallelism and scalability — different partitions can live on different brokers and be consumed simultaneously. Ordering is guaranteed **within** a partition, not across the whole topic.

**Q: What is a consumer group?**
A set of consumers sharing a group ID that divide the partitions among themselves, so each message is processed once by the group. It's how Kafka scales consumption.

**Q: What is the default Kafka port?**
9092.

**Q: Does the consumer delete messages after reading?**
No. Messages stay on disk until the retention period expires, so multiple independent consumers can read the same data.

**Q: Real-world applications of Kafka?**
Log aggregation, real-time analytics, IoT sensor pipelines, activity tracking, fraud detection, microservice communication.

---
---

# EXPERIMENT 4A
## Connecting MongoDB with Power BI

### AIM

To connect MongoDB with Microsoft Power BI and import data from a MongoDB database for visualization and analysis.

### ALGORITHM

1. Install MongoDB and Microsoft Power BI Desktop.
2. Start the MongoDB server.
3. Create a database named `StudentDB`.
4. Create a collection named `students`.
5. Insert the student records into the collection.
6. Open Power BI Desktop.
7. Click **Home → Get Data → MongoDB**.
8. Enter the MongoDB connection string.
9. Select the `StudentDB` database and `students` collection.
10. Load the data into Power BI.
11. Verify that the imported data is displayed in the Fields pane.

### PROGRAM

**MongoDB Commands**

```javascript
// Create Database
use StudentDB

// Create Collection and Insert Records
db.students.insertMany([
  {
    "RollNo": 101,
    "Name": "Rahul",
    "Department": "CSE",
    "Marks": 85
  },
  {
    "RollNo": 102,
    "Name": "Anitha",
    "Department": "ECE",
    "Marks": 90
  },
  {
    "RollNo": 103,
    "Name": "Vikram",
    "Department": "IT",
    "Marks": 78
  },
  {
    "RollNo": 104,
    "Name": "Sneha",
    "Department": "CSE",
    "Marks": 92
  }
])

// Display Records
db.students.find()
```

**Power BI Procedure**

1. Open Power BI Desktop.
2. Click **Home → Get Data**.
3. Select **MongoDB**.
4. Enter the server connection: `mongodb://localhost:27017`
5. Select `StudentDB`.
6. Select the `students` collection.
7. Click **Load**.

### OUTPUT

**MongoDB shell:**

```
test> use StudentDB
switched to db StudentDB

StudentDB> db.students.insertMany([ ... ])
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('6a50b6c5162189a663f04963'),
    '1': ObjectId('6a50b6c5162189a663f04964'),
    '2': ObjectId('6a50b6c5162189a663f04965'),
    '3': ObjectId('6a50b6c5162189a663f04966')
  }
}

StudentDB> db.students.find()
[
  { _id: ObjectId('6a50b6c5162189a663f04963'), RollNo: 101, Name: 'Rahul',  Department: 'CSE', Marks: 85 },
  { _id: ObjectId('6a50b6c5162189a663f04964'), RollNo: 102, Name: 'Anitha', Department: 'ECE', Marks: 90 },
  { _id: ObjectId('6a50b6c5162189a663f04965'), RollNo: 103, Name: 'Vikram', Department: 'IT',  Marks: 78 },
  { _id: ObjectId('6a50b6c5162189a663f04966'), RollNo: 104, Name: 'Sneha',  Department: 'CSE', Marks: 92 }
]
```

**The imported dataset appears in Power BI:**

| RollNo | Name | Department | Marks |
|---|---|---|---|
| 101 | Rahul | CSE | 85 |
| 102 | Anitha | ECE | 90 |
| 103 | Vikram | IT | 78 |
| 104 | Sneha | CSE | 92 |

### RESULT

Thus, MongoDB was successfully connected with Microsoft Power BI, and the student dataset was imported successfully for visualization.

---

### 📌 Understand This

**MongoDB vocabulary vs SQL — memorise this mapping, it's asked constantly:**

| SQL (RDBMS) | MongoDB |
|---|---|
| Database | Database |
| Table | **Collection** |
| Row / Record | **Document** |
| Column | **Field** |
| Primary key | **`_id`** |
| JOIN | Embedded documents / `$lookup` |

**Why MongoDB is a "NoSQL" database:**
- It stores **BSON** (Binary JSON) documents, not rows in fixed tables.
- It is **schema-less** — different documents in the same collection can have different fields.
- It scales **horizontally** (add more machines / sharding) rather than vertically.

**What is `_id`?** MongoDB automatically adds a unique `ObjectId` to every document if you don't supply one. It acts as the primary key. That's why `find()` shows an `_id` field you never inserted.

**`insertOne` vs `insertMany`:** exactly what they sound like — one document vs an array of documents in a single call.

**`db.students.find()`** — the equivalent of `SELECT * FROM students`. Add a filter to narrow it: `db.students.find({Department: "CSE"})` ≡ `WHERE Department='CSE'`.

**Reading the connection string `mongodb://localhost:27017`:**
- `mongodb://` → the protocol
- `localhost` → the server is on this machine
- `27017` → MongoDB's **default port** (remember this number)

**Why connect a NoSQL database to a BI tool?** MongoDB stores the data well but has no visualization capability. Power BI can't store big data but visualizes brilliantly. The connector bridges them — this is the standard "storage layer + presentation layer" architecture.

### ⚡ Viva Q&A

**Q: What is MongoDB?**
An open-source, document-oriented NoSQL database that stores data as flexible, JSON-like BSON documents.

**Q: SQL vs NoSQL?**
SQL databases are relational with a fixed schema, use tables and rows, and scale vertically. NoSQL databases are non-relational, schema-flexible, use documents/key-value/column/graph models, and scale horizontally — better suited to unstructured big data.

**Q: What is BSON?**
Binary JSON — MongoDB's storage format. It extends JSON with extra types like `Date`, `ObjectId` and binary data, and is faster to parse.

**Q: What is Power BI?**
A Microsoft business intelligence tool for connecting to data sources, transforming data and building interactive reports and dashboards.

**Q: What is sharding?**
Horizontally partitioning data across multiple machines so a collection larger than one server can be stored and queried.

**Q: What is the default MongoDB port?**
27017.

---
---

# EXPERIMENT 4B
## Creating Basic Visualizations in Power BI

### AIM

To create basic visualizations such as tables, bar charts and pie charts in Microsoft Power BI using the imported MongoDB dataset, and to customize their formatting.

### ALGORITHM

1. Open the Power BI report containing the imported student dataset.
2. Verify that all fields are available.
3. Create a Table visualization.
4. Create a Clustered Column Chart.
5. Create a Pie Chart.
6. Customize titles, colors, labels and formatting.
7. Save the Power BI report.

### PROGRAM

**Dataset used** — the dataset imported from Experiment 4(a):

| RollNo | Name | Department | Marks |
|---|---|---|---|
| 101 | Rahul | CSE | 85 |
| 102 | Anitha | ECE | 90 |
| 103 | Vikram | IT | 78 |
| 104 | Sneha | CSE | 92 |

**Create Table**

1. Click **Table** visualization.
2. Drag the following fields into **Values**: RollNo, Name, Department, Marks.

**Create Clustered Column Chart**

1. Select **Clustered Column Chart**.
2. Drag **Department** to **Axis**.
3. Drag **Marks** to **Values**.

Power BI automatically calculates:

| Department | Total Marks |
|---|---|
| CSE | 177 |
| ECE | 90 |
| IT | 78 |

**Create Pie Chart**

1. Select **Pie Chart**.
2. Drag **Department** to **Legend**.
3. Drag **Department** again to **Values**.

Power BI automatically counts the records:

| Department | Number of Students |
|---|---|
| CSE | 2 |
| ECE | 1 |
| IT | 1 |

**Formatting**

Use the **Format Visual** pane to:
- Change the chart title
- Enable data labels
- Change font size
- Change chart colors
- Add borders and background color

### OUTPUT

**Table Visualization**

| RollNo | Name | Department | Marks |
|---|---|---|---|
| 101 | Rahul | CSE | 85 |
| 102 | Anitha | ECE | 90 |
| 103 | Vikram | IT | 78 |
| 104 | Sneha | CSE | 92 |

**Clustered Column Chart**

| Department | Total Marks |
|---|---|
| CSE | 177 |
| ECE | 90 |
| IT | 78 |

**Pie Chart**

| Department | Student Count |
|---|---|
| CSE | 2 |
| ECE | 1 |
| IT | 1 |

### RESULT

Thus, the imported MongoDB dataset was successfully used to create **Table**, **Clustered Column Chart** and **Pie Chart** visualizations in Microsoft Power BI. The visualizations were successfully customized using formatting options.

---

### 📌 Understand This

**Where does 177 come from?** CSE has two students — Rahul (85) and Sneha (92). `85 + 92 = 177`. When you drag a numeric field into **Values**, Power BI applies an **implicit aggregation** — `Sum` by default. It didn't ask you; it just summed. You can change it to Average, Count, Min or Max by clicking the field's dropdown.

⚠️ **Note the subtle point:** total marks per department is a slightly misleading metric — CSE "wins" only because it has more students. **Average** would be the fairer comparison (CSE = 88.5, ECE = 90, IT = 78). Mentioning this in a viva is a strong answer.

**Why drag `Department` twice for the pie chart?** Because the two drops mean different things:
- **Legend** → what defines each slice (the category)
- **Values** → how big each slice is (the measure)

Since `Department` is text, Power BI can't sum it — so it falls back to **Count**, giving you the number of students per department. That's the trick that makes it work.

**Measure vs Dimension — core BI concept:**

| Dimension | Measure |
|---|---|
| Qualitative, describes | Quantitative, is measured |
| Department, Name | Marks, Sales, Profit |
| Goes on the axis / legend | Goes into Values |
| Sliced *by* | Aggregated |

**Choosing the right chart type:**

| Chart | Best for |
|---|---|
| **Table** | Exact values, record-level detail |
| **Column / Bar** | Comparing a measure across categories |
| **Line** | Trends over time |
| **Pie** | Part-to-whole proportion (use only with few categories) |
| **Scatter** | Relationship/correlation between two measures |

### ⚡ Viva Q&A

**Q: What is a dashboard?**
A single view combining multiple related visualizations, often interactive, giving an at-a-glance overview of key metrics.

**Q: What is DAX?**
Data Analysis Expressions — Power BI's formula language for creating calculated columns and measures (e.g. `Total Marks = SUM(Students[Marks])`).

**Q: What is Power Query?**
The data transformation engine in Power BI (the "Transform Data" window), used to clean, reshape, filter and merge data before loading.

**Q: Power BI vs Tableau?**
Both are BI/visualization tools. Power BI integrates tightly with the Microsoft ecosystem and is generally cheaper; Tableau is often considered stronger at complex visual analytics and handling very large datasets.

**Q: What are the three components of Power BI?**
Power BI **Desktop** (authoring), Power BI **Service** (cloud publishing/sharing), and Power BI **Mobile** (viewing on devices).

**Q: Why is a pie chart a poor choice for many categories?**
Humans compare angles badly. Beyond about 5 slices, differences become unreadable — a bar chart is clearer.

---
---

# EXPERIMENT 5A
## Tableau Data Visualization and Dashboard Creation

### AIM

To connect Tableau to a dataset (CSV, Excel or Database), create interactive visualizations such as bar charts, line charts and scatter plots, customize visualizations, apply filters, design an interactive dashboard, and perform basic forecasting.

### ALGORITHM

1. Open Tableau Desktop.
2. Connect Tableau to a CSV, Excel or database dataset.
3. Load the dataset into Tableau.
4. Verify the imported data fields.
5. Create a bar chart to visualize categorical data.
6. Create a line chart to display trends over time.
7. Create a scatter plot to analyze relationships between variables.
8. Customize the visualizations by modifying colors, labels and formatting.
9. Add filters for interactive data analysis.
10. Create a dashboard by combining multiple visualizations.
11. Apply forecasting to analyze future trends.
12. Save and publish the Tableau workbook.

### PROGRAM

**Step 1: Open Tableau Desktop.**

**Step 2: Connect to the dataset**
- Click **Connect**.
- Select **Microsoft Excel** or **Text File (CSV)**.
- Browse and open the dataset.

**Step 3: Load the data into Tableau**
- Drag the required sheet to the Data Source page.
- Click **Sheet 1**.

**Step 4: Create a Bar Chart**
- Drag **Category** to **Columns**.
- Drag **Sales** to **Rows**.
- Select **Bar Chart** from **Show Me**.

**Step 5: Create a Line Chart**
- Drag **Order Date** to **Columns**.
- Drag **Sales** to **Rows**.
- Select **Line Chart**.

**Step 6: Create a Scatter Plot**
- Drag **Sales** to **Columns**.
- Drag **Profit** to **Rows**.
- Drag **Category** to **Color**.

**Step 7: Customize the Charts**
- Change colors.
- Add data labels.
- Format fonts and titles.

**Step 8: Add Filters**
- Drag **Region** (or any field) to the **Filters** shelf.
- Enable **Show Filter**.

**Step 9: Create Dashboard**
- Click **New Dashboard**.
- Drag the Bar Chart, Line Chart and Scatter Plot into the dashboard.
- Arrange the charts properly.
- Add filters for interactive analysis.

**Step 10: Save the workbook**
- Click **File → Save As**.
- Save the workbook as `Tableau_Dashboard.twbx`.

### OUTPUT

**Bar Chart** — Sales by Category:

| Category | Sales |
|---|---|
| Clothing | 20,80,851 |
| Electronics | 23,93,916 |
| Furniture | 17,37,718 |

**Line Chart** — Sales trend across Order Date.

**Scatter Plot** — Sales vs Profit, colored by Category.

**Dashboard** — all three visualizations combined on one canvas with an interactive **Region** filter (All / East / North / South / West).

The workbook is saved as `Tableau_Dashboard.twbx`.

### RESULT

The Tableau dataset was successfully connected and analyzed. Interactive visualizations including bar chart, line chart and scatter plot were created, customized and combined into a dashboard. Filters and forecasting features were applied successfully for interactive data analysis.

---

### 📌 Understand This

**Tableau's core concept — Dimensions vs Measures.** Tableau automatically classifies every field when the data loads:

| | Dimensions (blue) | Measures (green) |
|---|---|---|
| Data type | Categorical / date | Numeric |
| Example | Category, Region, Order Date | Sales, Profit, Quantity |
| Behaviour | **Slice** the data | Get **aggregated** (SUM by default) |

That colour coding is why the shelves show `SUM(Sales)` in green and `Category` in blue. **This is the same Dimension/Measure idea as Power BI** — one concept, two tools.

**Rows and Columns shelves** simply control the axes:
- Field on **Columns** → X-axis
- Field on **Rows** → Y-axis

**Why does each chart come out the way it does?**

| Chart | Recipe | Why it works |
|---|---|---|
| **Bar** | Dimension on Columns + Measure on Rows | Compares a number across discrete categories |
| **Line** | **Date** on Columns + Measure on Rows | Tableau recognises the date and creates a continuous time axis → shows trend |
| **Scatter** | **Measure on Columns + Measure on Rows** | Two numbers on both axes reveals correlation |

Notice the scatter plot is the odd one out — it's the only chart with a *measure* on the horizontal axis. That's the giveaway for identifying it.

**What is "Show Me"?** The panel in the top-right that suggests chart types based on the fields you've selected, and greys out the ones that don't fit your data.

**What is the Marks card?** It controls the visual encoding of your data points — **Color, Size, Label, Detail, Tooltip, Shape**. Dragging `Category` to **Color** in Step 6 is what colours the scatter points by category, adding a third variable to a 2-D chart.

**File formats — a very likely viva question:**

| Extension | Contains |
|---|---|
| **`.twb`** | Workbook only — just the instructions/layout. **Needs the original data file** to open elsewhere. |
| **`.twbx`** | Packaged workbook — the layout **plus a copy of the data** inside. Self-contained, shareable. |

You saved as `.twbx` precisely so the file works on any machine.

### ⚡ Viva Q&A

**Q: What is Tableau?**
A data visualization and business intelligence tool for creating interactive charts, dashboards and stories using drag-and-drop, with little or no coding.

**Q: What are the Tableau products?**
Tableau **Desktop** (authoring), Tableau **Server** (private sharing within an organisation), Tableau **Online** (cloud-hosted), Tableau **Public** (free, but published workbooks are publicly visible), Tableau **Prep** (data cleaning).

**Q: What is a dashboard vs a story?**
A **dashboard** is multiple views on one screen. A **story** is a sequence of dashboards/sheets arranged as narrative steps to walk an audience through an insight.

**Q: Difference between Live connection and Extract?**
**Live** queries the source database in real time — always current, but slower and dependent on the source. **Extract (`.hyper`)** takes a compressed local snapshot — much faster, works offline, but needs refreshing.

**Q: What is a calculated field?**
A new field you define with a formula from existing fields, e.g. `Profit Ratio = SUM([Profit])/SUM([Sales])`.

**Q: Why is a filter useful in a dashboard?**
It makes the dashboard interactive — the viewer can narrow to one Region and every chart updates together, instead of you building a separate dashboard per region.

---
---

# EXPERIMENT 5B
## Tableau Analytics, Forecasting, Web Embedding and Apache Superset

### AIM

To apply Tableau's built-in analytics functions for data analysis, perform trend analysis, forecasting and statistical calculations, embed Tableau visualizations in web pages, and explore Apache Superset for interactive dashboards and data visualization.

### ALGORITHM

1. Open Tableau Desktop.
2. Connect Tableau to the sales dataset.
3. Create a line chart using Order Date and Sales.
4. Apply trend lines to analyze data trends.
5. Enable forecasting using Tableau Analytics.
6. Perform statistical calculations such as average and total sales.
7. Create an interactive dashboard.
8. Publish the dashboard to Tableau Public.
9. Embed the published visualization into a web page.
10. Open Apache Superset.
11. Import the same dataset into Apache Superset.
12. Create charts and dashboards.
13. Save the dashboard.

### PROGRAM

**Step 1: Open Tableau Desktop.**

**Step 2: Connect to `sales_data.csv`**
- Click **Connect → Text File**
- Select `sales_data.csv`

**Step 3: Create a Line Chart**
- Drag **Order Date** → **Columns**.
- Drag **Sales** → **Rows**.

**Step 4: Add Trend Line**
- Click **Analytics**.
- Drag **Trend Line** onto the chart.

**Step 5: Apply Forecast**
- Select **Analysis → Forecast → Show Forecast**.

**Step 6: Statistical Calculation**
- Create a calculated field:

```
Average Sales = AVG([Sales])
```

- Display the average sales value.

**Step 7: Create Dashboard**
- Add the Line Chart and Bar Chart.
- Add **Region** as a filter.

**Step 8: Publish Dashboard**
- Click **Server → Tableau Public → Save to Tableau Public**.

**Step 9: Embed Dashboard**
- Copy the Embed Code from Tableau Public.
- Create an HTML file:

```html
<html>
<head>
<title>Tableau Dashboard</title>
</head>
<body>
<iframe src="https://public.tableau.com/views/YourDashboard" width="900" height="600">
</iframe>
</body>
</html>
```

**Step 10: Apache Superset**
- Open Apache Superset.
- Login.
- Upload `sales_data.csv`.
- Create a Dataset.
- Create:
  - Bar Chart
  - Line Chart
  - Pie Chart
- Create a Dashboard.
- Save the dashboard.

### OUTPUT

- **Line chart with trend line** — a dashed straight line showing the overall upward/downward direction of sales over time.
- **Forecast** — the line extends beyond the last actual data point, with a shaded confidence band showing the estimate range. The legend distinguishes **Actual** from **Estimate**.
- **Average Sales** — the calculated field displays the value (e.g. `29,023`).
- **Dashboard** — line chart, bar chart and the Average Sales figure, with an interactive Region filter (All / East / North / South / West).
- **Published** to Tableau Public at a public URL.
- **Embedded** successfully into an HTML page via the `<iframe>`.
- **Apache Superset** — the same dataset visualized as bar, line and pie charts, assembled into a saved dashboard.

### RESULT

The Tableau analytics features were successfully applied to perform trend analysis, forecasting and statistical calculations. The dashboard was created, published and embedded into a web page. The same dataset was successfully visualized using Apache Superset by creating interactive charts and dashboards.

---

### 📌 Understand This

**Trend line vs Forecast — don't mix these up:**

| | Trend Line | Forecast |
|---|---|---|
| Direction | Looks at **existing** data | Projects into the **future** |
| Purpose | Summarises the pattern you already have | Predicts values you don't have yet |
| Appearance | A line fitted through your points | Extends past the last data point, with a **confidence band** |
| Where to find it | Analytics pane → drag Trend Line | Analysis menu → Forecast → Show Forecast |

**What is the shaded band around the forecast?** The **prediction/confidence interval** (95% by default). The true future value is expected to fall inside it. It **widens** the further out you forecast — because uncertainty grows with distance. Being able to explain that widening is a strong viva answer.

**How does Tableau forecast?** It uses **exponential smoothing**, which weights recent observations more heavily than older ones and can account for trend and seasonality. Requirements: a **date dimension** and at least a handful of data points (Tableau needs ~5 for a non-seasonal, ~2 full cycles for a seasonal model).

**`AVG([Sales])` vs `SUM([Sales])`.** Tableau aggregates measures by SUM by default. The calculated field explicitly requests the mean instead. Both are **aggregate** functions — they compute across all rows in the current view, so the number changes when you filter by Region. That's the whole point of interactivity.

**What does embedding do?** Publishing to Tableau Public puts your dashboard on the web at a URL. The `<iframe>` tag then pulls that live page into *your* website. The dashboard stays **fully interactive** inside the iframe — filters still work. `width` and `height` set the display box in pixels.

⚠️ **Important caution about Tableau Public:** everything you publish there is **visible to anyone on the internet**. It is free, but never use it for confidential or personal data — that's what Tableau Server/Online are for. Worth stating in a viva.

**Tableau vs Apache Superset — why do both?**

| | Tableau | Apache Superset |
|---|---|---|
| Licence | Commercial (paid) | **Open source**, free (Apache Foundation) |
| Installation | Desktop application | Web-based, server-hosted |
| Origin | Tableau Software / Salesforce | Created at Airbnb |
| Querying | Drag-and-drop, VizQL | Drag-and-drop **plus SQL Lab** for raw SQL |
| Strength | Polished analytics, huge feature set | Free, scalable, integrates with many SQL engines |

The experiment does the *same task in both* deliberately — to show that the visualization concepts (dataset → chart → dashboard) are tool-independent.

**Superset's workflow:** Upload CSV → create a **Dataset** (Superset's registered, queryable view of the data) → build **Charts** from it → assemble charts into a **Dashboard**. You must create the dataset first; charts are always built on a dataset, never on a raw file.

### ⚡ Viva Q&A

**Q: What is forecasting?**
Using historical data patterns to estimate future values.

**Q: What method does Tableau use for forecasting?**
Exponential smoothing.

**Q: What are the requirements for forecasting in Tableau?**
A date/time dimension, a measure to forecast, and enough historical data points.

**Q: What is a confidence interval?**
A range within which the true value is expected to lie with a stated probability (95% by default in Tableau).

**Q: What is Apache Superset?**
An open-source, web-based data exploration and visualization platform, originally developed at Airbnb and now an Apache project.

**Q: Advantage of Superset over Tableau?**
It is free and open source, browser-based (no desktop install for viewers), and connects natively to many SQL engines — good for organisations avoiding licence costs.

**Q: What is an iframe?**
An "inline frame" — an HTML element that embeds one web page inside another.

**Q: Can you embed a Tableau dashboard without publishing it?**
No. It must be hosted somewhere accessible (Tableau Public/Server/Online) before an iframe can load it.

---
---

# ⚡ LAST-MINUTE CHEAT SHEET

> If you only have 30 minutes left, read this section.

## 1. The Big Picture — how the whole syllabus fits together

```
   STORE                PROCESS                    ANALYSE            VISUALIZE
   ─────                ───────                    ───────            ─────────
   HDFS      →   MapReduce (Java, low-level)  →   Spark MLlib   →   Power BI
   MongoDB   →   Pig (scripting, high-level)       (ML models)       Tableau
             →   Kafka (real-time streaming)                        Superset
             ↑
          Sqoop imports from MySQL
```

Every experiment sits in one of these four columns. If you can place an experiment in the pipeline, you can explain why it exists.

---

## 2. HDFS Commands — memorise this table

| Command | Purpose |
|---|---|
| `hdfs dfs -mkdir /input` | Create a directory |
| `hdfs dfs -ls /input` | List contents |
| `hdfs dfs -put file.csv /input/` | Upload local → HDFS |
| `hdfs dfs -get /input/file.csv .` | Download HDFS → local |
| `hdfs dfs -copyFromLocal src dst` | Upload (source must be local) |
| `hdfs dfs -copyToLocal src dst` | Download (destination must be local) |
| `hdfs dfs -cat /input/file.csv` | Display file contents |
| `hdfs dfs -tail /input/file.csv` | Show last few lines |
| `hdfs dfs -cp src dst` | Copy within HDFS |
| `hdfs dfs -mv src dst` | Move within HDFS |
| `hdfs dfs -rm /input/file.csv` | Delete a file |
| `hdfs dfs -rm -r /input` (or `-rmr`) | Delete recursively |
| `hdfs dfs -du /input/file.csv` | File size |

**Startup / verification**

```bash
start-dfs.sh        # NameNode + DataNode
start-yarn.sh       # ResourceManager + NodeManager
start-all.sh        # everything
jps                 # verify daemons are running
hdfs namenode -format   # ONCE, at setup only
```

---

## 3. Ports & Numbers — easy marks, easy to forget

| Number | What it is |
|---|---|
| **9000** | HDFS / NameNode RPC (`fs.defaultFS`) |
| **9870** | NameNode web UI (Hadoop 3) — *50070 in Hadoop 2* |
| **8088** | YARN ResourceManager web UI |
| **9092** | Kafka broker |
| **27017** | MongoDB |
| **128 MB** | Default HDFS block size (Hadoop 2/3) |
| **3** | Default replication factor (you use **1** in the lab) |

---

## 4. Output file naming — instantly recognisable

| File | Meaning |
|---|---|
| `part-m-00000` | Output of a **Mapper** (map-only job, e.g. Sqoop) |
| `part-r-00000` | Output of a **Reducer** (full MapReduce job) |
| `_SUCCESS` | Empty marker — the job finished without failure |

---

## 5. Pig Latin quick reference

```pig
data   = LOAD '/input/emp.csv' USING PigStorage(',') AS (id:int, name:chararray, dept:chararray, sal:int);
DUMP data;                                        -- print to screen
high   = FILTER data BY sal > 50000;              -- WHERE
grp    = GROUP data BY dept;                      -- GROUP BY
cnt    = FOREACH grp GENERATE group AS Dept, COUNT(data) AS Total;   -- SELECT
srt    = ORDER data BY sal DESC;                  -- ORDER BY
STORE srt INTO '/output/sorted' USING PigStorage(',');   -- write to HDFS
```

- **`DUMP` = screen** (debug) · **`STORE` = HDFS** (final)
- **`group`** is the reserved field holding the grouping key
- Types: `int`, `long`, `float`, `double`, **`chararray`** (not "string"), `bytearray`
- Pig is **lazy** — nothing runs until `DUMP` or `STORE`

---

## 6. Kafka quick reference

```
kafka-storage.bat random-uuid                       # 1. get Cluster ID
kafka-storage.bat format --standalone -t "<ID>" -c config\controller.properties
kafka-server-start.bat config\controller.properties  # 2. controller
kafka-storage.bat format -t "<ID>" -c config\broker.properties
kafka-server-start.bat config\broker.properties      # 3. broker
kafka-topics.bat --create --topic SensorLogs --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1
kafka-console-producer.bat --topic SensorLogs --bootstrap-server localhost:9092
kafka-console-consumer.bat --topic SensorLogs --from-beginning --bootstrap-server localhost:9092
```

**Producer → Topic (partitions) → Broker → Consumer**, tracked by **offset**.

**KRaft** = Kafka manages its own metadata via the Raft protocol. **No ZooKeeper.** Removed entirely in Kafka 4.0.

---

## 7. Spark ML — one pipeline, three algorithms

```python
SparkSession → createDataFrame → VectorAssembler → randomSplit → .fit() → .transform() → Evaluator
```

| | 2D Linear Regression | 2E K-Means | 2F Random Forest |
|---|---|---|---|
| Type | Supervised | **Un**supervised | Supervised |
| Task | Regression (number) | Clustering | Classification (class) |
| Key params | — | `k=2` | `numTrees=20`, `maxDepth=5` |
| Metric | **RMSE** (lower better), **R²** (→1 better) | **WSSSE** (lower better) | **Accuracy** |
| Has `labelCol`? | Yes | **No** | Yes |
| Train/test split? | Yes | **No** | Yes |

**`VectorAssembler`** = merges several feature columns into ONE vector column called `features`. Spark MLlib requires it. Nothing is calculated.

- **RMSE** — average error, in the target's own units
- **R²** — fraction of variance explained (0 to 1)
- **WSSSE** — total squared distance of points from their cluster centre; choose k by the **Elbow Method**
- **Centroid** = the mean of the points in a cluster

---

## 8. MongoDB ↔ SQL mapping

| SQL | MongoDB |
|---|---|
| Table | **Collection** |
| Row | **Document** |
| Column | **Field** |
| Primary key | **`_id`** (auto `ObjectId`) |
| `SELECT *` | `db.students.find()` |
| `INSERT` | `db.students.insertMany([...])` |

Stores **BSON** (Binary JSON) · schema-less · scales horizontally.

---

## 9. Visualization concepts (Power BI + Tableau share these)

| Dimension | Measure |
|---|---|
| Categorical / date | Numeric |
| Department, Region, Order Date | Sales, Marks, Profit |
| Goes on Axis / Legend / Columns | Goes into Values / Rows |
| Slices the data | Gets **aggregated** (SUM by default) |

**Chart recipes in Tableau:**
- **Bar** = Dimension on Columns + Measure on Rows
- **Line** = **Date** on Columns + Measure on Rows
- **Scatter** = **Measure on BOTH** Columns and Rows

**File types:** `.twb` = layout only (needs the data file) · `.twbx` = **packaged**, includes the data, shareable.

**Trend line** looks at existing data · **Forecast** projects the future with a widening confidence band (exponential smoothing).

---

## 10. Aim & Result — the one-liners

If you blank in the exam, every experiment's Result follows the same shape:

> "Thus, the **[task]** using **[tool]** was executed successfully, and **[what was verified]**."

---

## 11. Mistakes that cost marks

1. ❌ **Re-running a MapReduce job without deleting the output directory.** Hadoop refuses to overwrite. Fix: `hdfs dfs -rm -r /output`
2. ❌ **Formatting the NameNode more than once.** Do it only at setup, or you orphan DataNode blocks.
3. ❌ **Class name ≠ filename ≠ name in the `hadoop jar` command.** All three must match, or `ClassNotFoundException`.
4. ❌ **Writing `string` in Pig.** It's **`chararray`**.
5. ❌ **Forgetting `--from-beginning`** on the Kafka consumer — you'll see nothing if the producer ran first.
6. ❌ **Using different Cluster IDs** when formatting the Kafka controller and broker. Must be identical.
7. ❌ **Setting replication-factor > 1** with a single broker/DataNode. There's nowhere to put the copies.
8. ❌ **Sqoop with multiple mappers and no primary key.** Use `--m 1` or specify `--split-by`.
9. ❌ **Forgetting `VectorAssembler`** in Spark ML. The algorithm will reject separate feature columns.
10. ❌ **Missing semicolons** in Pig Latin — every statement needs one.

---

## 12. Ten questions they're most likely to ask

1. **What are the Hadoop daemons?** → NameNode, DataNode, Secondary NameNode, ResourceManager, NodeManager.
2. **NameNode vs DataNode?** → Metadata (master) vs actual data blocks (slave).
3. **What are the three Hadoop modes?** → Standalone, Pseudo-distributed, Fully-distributed.
4. **Phases of MapReduce?** → Map → Shuffle & Sort → Reduce.
5. **Combiner vs Reducer?** → Combiner is a local, optional mini-reducer on the mapper node; reducer runs after shuffle, guaranteed.
6. **What is Sqoop?** → SQL-to-Hadoop; bulk transfer between RDBMS and HDFS. `import` = in, `export` = out.
7. **Pig vs Hive?** → Pig = procedural data-flow (Pig Latin), schema optional, for ETL/programmers. Hive = declarative SQL-like (HiveQL), schema required, for analysts.
8. **What is KRaft?** → Kafka's built-in Raft-based metadata management, replacing ZooKeeper.
9. **Supervised vs unsupervised?** → With labels (Linear Regression, Random Forest) vs without (K-Means).
10. **SQL vs NoSQL?** → Fixed schema, tables, vertical scaling vs flexible schema, documents, horizontal scaling.

---

**Good luck tomorrow. You've got this.** 🎯
