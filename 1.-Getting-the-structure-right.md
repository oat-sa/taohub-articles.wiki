All articles, tutorials, FAQ etc. need follow a certain basic structure. 

## Comment section
They can, but do not have to start with a section of meta data. Most meta data, such as authorship, creation date as well as a basic set of tags are taken from Github directly. You can however enhance or override them. The format used for meta data is YAML and it's enclosed by HTML comments `<!-- -->`.

### Examples
```yaml
	<!--
	   created_at: 2016-12-19  # overrides info from `commit`
	   contributors:           # overrides info from `commit`, 
	     - Full Name           # github login works as well
	     - Another Name
	   author: Main Author     # works like contributors
	   tags:                   # extends generated tag set
	     - some tag
	     - some other tag	     
	--> 
```
Alternative Syntax:
```yaml
	<!--
	   created_at: 2016-12-19
	   contributors: [Full Name or github login, Another Name]
	   author: Main Author
	   tags: [some tag, some other tag]	     
	--> 
```
## Document title
Start every document with a title preceded by one hash. While obviously every article should be structured in a semantic manner the title element is extra important as it's used for the URL and such. Without a title the document will not appear in the TAO Hub

## Synopsis
A short description of what the article is about. This is for instance used in every listing, e.g. the search results. This is not mandatory and can be ommited in shorter articles such as FAQ.

## The actual article
Whatever you have to say.

### Resources
If you are using images etc, place them in the directory *resources*.

--- 

[Comments and suggestions](https://github.com/oat-sa/taohub-articles/issues)





