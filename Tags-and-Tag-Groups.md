<!--
tags: ["TaoHub Meta:Tags and Tag Groups", "TaoHub Meta:Meta Data", "TaoHub:How to", "TaoHub:Meta Data"] 
--> 
> Tags associate an article with multiple topics and are displayed under *Tags* in the site navigation. They can also be added to *Tag Groups* to better structure the navigation.

Many tags and are generated during import based on other meta information. If a document for instance comes from an TAO extension (e. g. Rest API or Wiki articles) the name and description of the extension is used. Articles that originally have been part of the TAO Forge are enriched by meta data from the forge export. This chapter discusses how to edit the tags in the [markdown meta data](Meta-Data).

## Basic rules
To avoid inconsistencies both, Tags and Tag Groups should follow some rules:

- use nouns rather than verbs or other forms
- start with an upper case letter and use regular spelling (no camel case etc.)
- use singular
- check the navigation for your topic at the TAO Hub - there might be already a tag that is similar enough to what you intend to use.

## Vanilla syntax
Tags are simply arrays in YAML syntax
```yaml
   tags: [Some Tag, Another Tag, ...]
   # alternatively
   tags:
       - Some Tag
       - Another Tag
       - ....
```

## Tags in Groups
There are several ways to create Tag Groups, either with the syntax `Group:Tag` or `[Group: [Tag, ...]]`. Note, that you **must use quotes** with the first pattern.
```yaml
   tags: ["Group:Some Tag", "Group:Another Tag", "Another Group:Yet another tag"]
   # alternatively
   tags:
       Group:
           - Some Tag
           - Another Tag
       Another Group:
           - Yet another tag
           - ....
```
## And what does this look like?

![Tags an Tag Groups](resources/tags-and-tag-groups.png)

