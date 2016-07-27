# Blog Post for Word Count

In a publicly available GitHub project, koverse-spark-examples, we demonstrate the ease with which a spark transform can be integrated into the Koverse Data Lake.  The koverse-spark-examples project contains 2 examples; a WordCount transform and a Join transform.  In Koverse, transforms are a process by which one or more Data Sets leverage Spark or MapReduce jobs for data manipulation.  These are highly scalable and customizable analytics that can be reusable across all of your data.

The WordCount transform, the "Hello World" of parallel computation, is shown being applied to the text in a specific field of Records. The field name is a Parameter to the transform so we can run this transform on Records in different Data Sets without the field name being hardcoded. 

The Join transform shows how two input Data Sets can be joined together. The field names to join on are Parameters so we avoid hard coding.  This transform can be tested by running it on data sets created from the "departments.csv" and "employees.csv", found in koverse-spark-examples/src/main/resources/datasets, using the field name "departmentId" to join on.

In this blog post we will discuss building and deploying the koverse-spark-examples project and then running the WordCount transform on a data set created from the "tweets.jsonstream" example dataset using the field name "text".  Finally, we will demonstrate the search capability of Koverse to find the word with highest count.

Let us start by cloning the github repository for koverse-spark-examples and then build the project using ‘mvn clean install.’  There is a way to deploy the jar file using maven archetypes as well but that will be the focus of another blog post.  

Once the jar file is built, you can deploy the jar to Koverse by logging in as an administrator (or having administrative permissions) and then selecting the ADMIN tab.  On the ADMIN tab you will see several choices, select ADD-ONS.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Addon_Screen.png)

Select the koverse-spark-examples jar file from the target directory of the project.  A banner stating the upload was successful will be displayed and then you can scroll down in the window to see the various add-ons that have been installed.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Success_Addon.png)

Before we run the transform, we will load a data set to use for this demonstration.  Select the Add tab on the left.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Add_Screen.png)

Select UPLOAD FILES and then select the file to upload.  Today we will be uploading the tweets.jsonstream file found in koverse-spark-examples/src/main/resources/datasets.  

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Add_Data_Sets.png)

Select Next at the bottom of the screen (note: you may have to scroll down to find the Next button).  There are 3 steps to completing the file upload as noted at the top left of the screen.  The next step is Validate Data.  Make sure that the JSON Stream parser is selected.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Validate_Data.png)

Select Next at the bottom of the screen and move on to Step 3, Output to Data Set.  Name the data set test_tweets.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Output_to_Data_Set.png)

Now you are able to run the transform.  Select the TRANSFORMS tab on the left.  Select the test_tweets data set from the menu for Input data sets and type in test_tweets_java_word_count for the Output Data Set.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Transform.png)

Now, select the Java Word Count Example and enter text as the Text Field Name to perform the WordCount on and click on Save in the bottom right corner.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Transform_2.png)

After saving the transform, the following screen will be displayed.  Select Transform and then Run to run the WordCount transform.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Run_Transform.png)

In the History section, the Status of the job is displayed.  When a new data set is created 4 transforms are automatically created: Indexing, Sampling, Statistics, and Schema.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/History_Transform.png)

Select OVERVIEW to see that the WordCount transform finished and did indeed count the words in the tweets.jsonstream file.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Overview_Transform.png)

We can inspect the count Attribute by clicking on the down arrow on the right.  We can see on the pie chart that there are 3 possible values: 1, 2, or 3.  We can easily see that most of the words have a count of 1 and that a count of 3 is highest value.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Overview_Count.png)

Now we search on the attribute count for the value of 3 to see which word(s) appears the most in our test file.  On the top of the screen, we can click the ‘Limit search to test_tweets_java_word_countenter’ box.  We will then enter ‘count: 3’ into the search bar and hit the enter key.

![](https://github.com/Koverse/koverse-spark-examples/blob/master/docs/images/Search_and_Result_of_Data_Set.png)

We can see that the word morning is the word with count 3.

The Koverse Data Lake can transform data using well known MapReduce and Spark analytic frameworks.  These transformations can be deployed using a maven archetype or the UI and are executed by the Koverse server to ensure that data lineage, auditing and access controls are maintained.  For more information on Koverse, please visit our documentation page at http://koverse.readthedocs.io/en/2.1 or contact us at info@koverse.com.
