All articles, tutorials, FAQ etc. need follow a certain basic structure. 

## Comment section
They can, but do not have to start with a section of meta data. Most meta data, such as authorship, creation date as well as a basic set of tags are taken from Github directly. You can however enhance or override them. The format used for meta data is YAML and it's enclosed by HTML comments `<!-- -->`.

### Examples
```yaml
	<!--

	   created_at: 2016-12-19
	   contributors: 
	     - Full Name or github login
	     - Another Name
	   author: Main Author
	   tags:
	     - some tag
	     - some other tag	     
	--> 
```
Alterantive Syntax:
```yaml
	<!--

	   created_at: 2016-12-19
	   contributors: [Full Name or github login, Another Name]
	   author: Main Author
	   tags: [some tag, some other tag]	     
	--> 
```


## Document title
Start every document with a title preceded by one hash. Obviously every article should be structured semantically
