# Pipeline big data with airflow

- first we prepare the directory and airflow automaticaly detect the workflow 

![](img/image_0.png)

- we can trigger the workflow manually and we get the graph

![](img/image_1.png)

- we can inspect the logs of each step, this would allow us to debug in case of errors

![](img/image_2.png)

- we check the data folder and we found it full

![](img/image_3.png)

- we will modify the code and make it raise an error to see how debuging works
- we refresh and re-execute the pipeline and it fail in the step that raise the error

![](img/image_4.png)

- here is the log file of the failed step

![](img/image_5.png)

- we go fix the problem, and there is no need to re-execute the entire pipeline, if we clear the failed step it re-execute and the pipeline continue normaly

![](img/image_6.png)

- and here is the graph of the entire pipeline executed fine

![](img/image_7.png)