dbworkload is a tool we use to simulate data flowing into cockroach, developed by one of our colleagues with python.  We can install the tool with ```pip3 install "dbworkload[postgres]"```, and then add it to your path.  On Mac or Linux with Bash you can use:
```
echo -e '\nexport PATH=`python3 -m site --user-base`/bin:$PATH' >> ~/.bashrc 
source ~/.bashrc
```
For Windows you can add the location of the dbworkload.exe file (i.e. C:\Users\myname\AppData\Local\Packages\PythonSoftwareFoundation.Python.3.9_abcdefghijk99\LocalCache\local-packages\Python39\Scripts) to your Windows Path environment variable. The pip command above should provide the exact path to your local python executables.

Open a separate system terminal so we can run the property loader independently, don't forget to also load the virtual environment.
```
conda activate tf-macos
```

The number of connections we want to use during the simulation is a function of the number of database nodes and the number of vCPUs per node.  Below assumes a dual core processor running a single node instance for the demo.  We'll store the configuration as variables in the system shell window. On Mac variables are assigned like ```my_var="example"``` and on Windows we proceed the variable assignment with a $ symbol ```$my_var="example"```.
```
nodes=1
vCPUs_per_node=2
num_connections=$(( ${nodes} * ${vCPUs_per_node} * 4 ))
conn_str="postgresql://root@localhost:26257/defaultdb?sslmode=disable"
```

The process will load data based on the duration you provide, which is the total number of minutes.  You can restart the load and it will pick-up where it left off.  Also, transactions are batched together in a multi-value insert statement to increase throughput to the database, which is controlled by the batch size parameter.
```
duration=1
batch_size=128
```

Now we can execute the simulation using the above configuration.  But we also need to let the dbworkload utility know where the data files that will be loaded to the database are stored.  On **Mac** we can define the execute the following commands:
```
data_folder=$(pwd)/data
dbworkload run -w property_fileloader.py -c ${num_connections} --uri "$conn_str" -d $(( ${duration} * 60 )) \
    --args "{
        \"batch_size\": ${batch_size},
        \"data_folder\": \"${data_folder}\"
    }"
```
And on **Windows** we can use:
```
$data_folder=(Get-Location).Path + "\data\tmp"
dbworkload run -w property_fileloader.py -c ${num_connections} --uri "$conn_str" -d $(( ${duration} * 60 )) `
    --args "{
        ""batch_size"": ${batch_size},
        ""data_folder"": ""${data_folder}""
    }"
```

[<Back](https://github.com/roachlong/sample-similarity-search/wiki/12\)-Consume-Data) <div align="right">[Next>](https://github.com/roachlong/sample-similarity-search/wiki/14\)-Model-Training)</div>