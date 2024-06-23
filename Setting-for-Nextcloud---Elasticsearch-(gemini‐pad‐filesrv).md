![elasticsearch setting](https://github.com/dtmoyaji/gemini-pad/blob/master/doc/assets/setting_elastic.png)

this picure is example of elasticsearch setting.

The **cut off score** is the minimum document score that Elasticsearch returns. To avoid picking up irrelevant documents, it is generally recommended to set it around 85. This example intentionally sets the cutoff score to 1 to see if the configuration is working properly.

The **URL prefix** is a URL value that you specify to open the right place in Nextcloud when you click on a link in an internal document. When you install and use gemini-pad-filesrv, the documents are stored in the folder that opens at http://localhost:8080/apps/files/files. 